# Guia de Instalação, Configuração e Validação do Broadcom Endevor Webhook

> **Fonte:** Broadcom Endevor® 19.0 — documentação oficial (`ca_endevor_v19.0.0.pdf`)  
> **Versão do produto:** Endevor 19.0 (o Mainframe Webhook Server Binary é exclusivo desta versão)

---

## Sumário

1. [Visão Geral](#1-visão-geral)
2. [Pré-requisitos](#2-pré-requisitos)
3. [Passo 1 – Configurar o Activity Logging para Suporte ao Webhook](#3-passo-1--configurar-o-activity-logging-para-suporte-ao-webhook)
4. [Passo 2 – Implantar o Mainframe Webhook Server no CCS Apache Tomcat](#4-passo-2--implantar-o-mainframe-webhook-server-no-ccs-apache-tomcat)
5. [Passo 3 – Criar e Configurar um Webhook pela UI](#5-passo-3--criar-e-configurar-um-webhook-pela-ui)
6. [Passo 4 – (Opcional) Proteger a Configuração do Webhook](#6-passo-4--opcional-proteger-a-configuração-do-webhook)
7. [Passo 5 – Configurar Monitoramento e Relatórios](#7-passo-5--configurar-monitoramento-e-relatórios)
8. [Validação](#8-validação)
9. [Solução de Problemas](#9-solução-de-problemas)

---

## 1. Visão Geral

O **Mainframe Webhook Server** é um componente do pacote *Endevor Integrations for DevOps* que monitora diretórios USS em busca de eventos gerados pelo Endevor e os envia via HTTP POST a um endpoint de webhook. Isso permite a integração do Endevor com pipelines de CI/CD, ferramentas DevOps e sistemas de ITSM.

**Fluxo de funcionamento:**

```
Ação no Endevor (Add/Update/Generate/Move...)
        │
        ▼
Activity Logging → grava arquivo de evento em diretório USS
        │
        ▼
Mainframe Webhook Server → monitora diretório USS
        │
        ▼  HTTP POST (JSON ou XML)
Endpoint externo (payload URL)
```

**Tipos de eventos suportados:**

| Categoria | Ações monitoradas |
|-----------|-------------------|
| Element   | Add, Alter, Archive, Delete, Generate, Move, Restore, Retrieve, Signin, Transfer, Update |
| Package   | Cast, Execute (e demais ações de pacote) |

---

## 2. Pré-requisitos

Antes de iniciar a instalação, verifique os seguintes requisitos:

| Requisito | Detalhe |
|-----------|---------|
| **Endevor versão** | 19.0 (o binário do Webhook Server é exclusivo desta versão) |
| **CCS Apache Tomcat** | Instalado no mainframe de onde os eventos são originados |
| **Activity Logging** | Configurado para suporte ao Webhook (End-to-End Logging) |
| **Endevor Integrations for DevOps** | Pacote obtido no Broadcom Support (contém o arquivo `.war`) |
| **Permissões USS** | O usuário do Tomcat precisa de permissão de leitura e escrita no diretório de eventos e no diretório raiz do Webhook Server |
| **Perfil de segurança** | Funções `system administrator` definidas para habilitar o logging |

> **Nota:** Para o Apache Tomcat versão 10, copie o arquivo WAR para o diretório `webapps-javaee` em vez do diretório `webapps`.

---

## 3. Passo 1 – Configurar o Activity Logging para Suporte ao Webhook

O Activity Logging (End-to-End Logging / E2E) grava arquivos de log de eventos nos diretórios USS que serão monitorados pelo Webhook Server.

**Papel necessário:** System Administrator

### 3.1 Criar o membro PARMLIB

Crie (ou edite) um membro na biblioteca PARMLIB do Endevor com as instruções SCL de logging.

#### Sintaxe — Package Logging

```scl
PACKage LOGging ON
  FOR ACTIONS (CAST, EXECUTE)
  TO PATH /u/users/endevor/pkglog/ .

PACKage LOGging ON
  TO PATH /u/users/endevor/pkglog2/ .
```

> Quando a cláusula `FOR ACTIONS` é omitida, todas as ações de pacote são registradas.

#### Sintaxe — Element Logging

```scl
ELEment LOGging ON
  TO PATH /u/users/endevor/elmlog/
  FROm
    ENV PRD
    SYS ESCM180 .

ELEment LOGging ON
  TO PATH /u/users/endevor/Development/elmlog
  FROm
    ENV D* .

ELEment LOGging ON
  TO PATH /u/users/endevor/Finance/elmlog
  FROm
    ENV '*'
    SYSTem FINANCE .
```

> - Use cláusulas `FROM` múltiplas para restringir quais elementos são registrados por inventário (Environment/Stage) e classificação (System/Subsystem).
> - A correspondência é feita na ordem em que as instruções estão codificadas, da mais específica à menos específica.

### 3.2 Habilitar o End-to-End Logging

1. **Crie o membro PARMLIB** com as instruções SCL de Package Logging e/ou Element Logging conforme a seção 3.1.
2. **Atualize o parâmetro `E2ELOGMBR`** na Defaults Table (`C1DEFLTS`) para apontar para o membro PARMLIB criado.
3. **Monte e linkedite** a Defaults Table com o JCL de manutenção do site.

### 3.3 Verificar a configuração

Após o logging ser habilitado, utilize os seguintes recursos para validar a configuração:

- **Relatório `EN$TROPT`** — inclui a seção *End-to-End logging* com os parâmetros ativos.
- **Painel Site Information (ISPF)** — exibe o parâmetro `E2ELOGMBR`.
- **API de listagem de site** — campo `ALSIT_RS_E2ELOGMBR`.

Para verificar que o logging está configurado corretamente:

1. Execute um job batch que processe ações de elementos e inclua a instrução DD `EN$TROPT`.
2. Revise o relatório gerado para confirmar que os caminhos de log estão corretos.

> **Atenção:** Mesmo quando erros são encontrados, o processamento continua com os return codes associados às etapas do job. Nenhuma gravação de log ocorre para a ação com erro.

---

## 4. Passo 2 – Implantar o Mainframe Webhook Server no CCS Apache Tomcat

### 4.1 Obter o arquivo WAR

Acesse o **Broadcom Support** e baixe o pacote *Endevor Integrations for DevOps*. O arquivo `mfwebhookserver.war` (Web Application Archive) está incluído neste pacote.

### 4.2 Executar a instalação via JCL

Execute o membro JCL **WSTOMINS** com o parâmetro `ACTION=WEBHOOK`:

```jcl
// EXEC PGM=WSTOMINS,PARM='ACTION=WEBHOOK'
```

Este passo instala o Webhook Server na instância do CCS Apache Tomcat.

### 4.3 Copiar o arquivo WAR

- **Tomcat versão anterior a 10:** copie o arquivo WAR para `<tomcat_dir>/webapps/`
- **Tomcat versão 10:** copie o arquivo WAR para `<tomcat_dir>/webapps-javaee/`

### 4.4 Configurar parâmetros JVM (JAVA_OPTS)

Configure os parâmetros opcionais via variável `JAVA_OPTS` no script `catalina.sh` (ou `catalina.bat`):

| Parâmetro JVM | Descrição | Padrão |
|---------------|-----------|--------|
| `-Dmf.webhook.root` | Diretório raiz onde logs e configurações são armazenados | `$CATALINA_BASE` |
| `-Dmf.webhook.file.encoding` | Codificação dos arquivos de evento consumidos | `IBM01148` (z/OS) |
| `-Dmf.webhook.debug.level` | Nível de log de debug (`ALL`, `DEBUG`, `INFO`, `WARN`, `ERROR`, `FATAL`, `OFF`, `TRACE`) | `INFO` |
| `-Dmf.webhook.event.queue.max` | Número máximo de eventos na fila de eventos por configuração | `50` |
| `-Dmf.webhook.retries.max` | Número máximo de tentativas de reenvio para o endpoint | `3` |

**Exemplo de configuração no `catalina.sh`:**

```bash
export JAVA_OPTS="$JAVA_OPTS \
  -Dmf.webhook.root=/u/tomcat/webhook \
  -Dmf.webhook.file.encoding=IBM01148 \
  -Dmf.webhook.debug.level=INFO \
  -Dmf.webhook.event.queue.max=100 \
  -Dmf.webhook.retries.max=5"
```

> **Nota de segurança:** O Tomcat precisa de permissão de escrita no diretório especificado em `-Dmf.webhook.root` para armazenar logs e configurações.

### 4.5 Reiniciar o CCS Apache Tomcat

Após copiar o WAR e configurar os parâmetros JVM, reinicie o servidor Tomcat.

---

## 5. Passo 3 – Criar e Configurar um Webhook pela UI

### 5.1 Acessar a interface do Webhook Server

Abra um browser e acesse uma das seguintes URLs:

```
https://<hostname>:<port>/mfwebhookserver    ← recomendado (HTTPS)
http://<hostname>:<port>/mfwebhookserver
```

Substitua `<hostname>` e `<port>` pelo hostname e porta do servidor Tomcat.

### 5.2 Criar um novo webhook

1. Na página principal, clique no botão **+** (plus) para criar um webhook com parâmetros padrão.  
   O webhook não editado aparece na lista.
2. Clique com o botão direito no webhook (ou selecione o ícone de engrenagem) e escolha **Edit**.

### 5.3 Preencher o formulário de configuração

| Campo | Obrigatório | Descrição |
|-------|-------------|-----------|
| **Active** | — | Checkbox para ativar/desativar o webhook |
| **Application** | Sim | Aplicação a ser monitorada. Apenas **Endevor** é suportado |
| **Description** | Não | Descrição livre para identificação do webhook |
| **Payload URL** | Sim | URL do serviço REST onde os eventos serão enviados via HTTP POST |
| **Content type** | Sim | Formato do payload: **JSON** ou **XML** |
| **Watched directory** | Sim | Diretório USS a ser monitorado — deve corresponder ao `TO PATH` do Activity Logging |
| **Recursive** | — | Checkbox para monitorar também subdiretórios do diretório monitorado |
| **Events** | Sim | Tipos de eventos a monitorar. Selecione um ou mais, ou **ANY** para todos |
| **Authentication type** | Não | Tipo de autenticação para o endpoint: `Basic`, `Bearer`, `OAuth`, ou específico (ex.: `Splunk`) |
| **Authentication value** | Não | Chave de API / token para o endpoint. Se vazio, sem autenticação |
| **Max event aging threshold** | Não | Número de dias após os quais eventos não entregues são descartados |

### 5.4 Salvar e ativar

1. Preencha os campos e clique em **OK**.
2. O webhook aparece em **roxo** na lista enquanto a ativação é inicializada.
3. Após inicializado, o status muda para **Running**.

### 5.5 (Opcional) Configurar múltiplos endpoints

Para enviar eventos de um mesmo diretório para múltiplos endpoints:

1. Crie múltiplas configurações de webhook apontando para o **mesmo Watched directory**.
2. Especifique um endpoint diferente (Payload URL) em cada configuração.

> **Nota sobre aging:** Quando múltiplas configurações monitoram o mesmo diretório com diferentes valores de `max event aging threshold`, o **maior valor** é utilizado.  
> *Exemplo:* configuração A = 30 dias; configuração B = 20 dias → arquivos deletados após **30 dias**.

---

## 6. Passo 4 – (Opcional) Proteger a Configuração do Webhook

Restrinja o acesso à UI do Webhook Server a usuários específicos.

### 6.1 Definir Roles e Usuários no Tomcat

Edite o arquivo `<tomcat_dir>/conf/tomcat-users.xml`. Localize a seção de roles ao final do arquivo (comentada por padrão) e configure:

```xml
<tomcat-users>
  <role rolename="mfwebhook-admin"/>
  <user username="webhookadmin" password="s3cr3t" roles="mfwebhook-admin"/>
</tomcat-users>
```

> Siga as instruções comentadas no próprio arquivo para remover os comentários e substituir os valores de exemplo.

### 6.2 Configurar restrição de segurança no `web.xml`

Adicione as seguintes linhas antes de `</web-app>` no arquivo `<tomcat_dir>/conf/web.xml`:

```xml
<security-constraint>
  <web-resource-collection>
    <web-resource-name>MF Webhook Server</web-resource-name>
    <url-pattern>/*</url-pattern>
  </web-resource-collection>
  <auth-constraint>
    <role-name>mfwebhook-admin</role-name>
  </auth-constraint>
</security-constraint>

<login-config>
  <auth-method>BASIC</auth-method>
  <realm-name>Basic Authentication Area</realm-name>
</login-config>
```

### 6.3 Reiniciar o Tomcat e verificar

Reinicie o servidor Tomcat e acesse:

```
http://<host>:<port>/mfwebhookserver/#!/webhooks
```

O diálogo de credenciais deve ser exibido, permitindo acesso apenas com as credenciais definidas.

---

## 7. Passo 5 – Configurar Monitoramento e Relatórios

Acesse **Settings** na UI do Webhook Server e configure:

### 7.1 Notificações por e-mail

Configure o servidor SMTP para alertas de falha.

> **Importante:** O servidor SMTP deve estar configurado para ouvir na **porta 25**.

### 7.2 Gerenciamento de webhooks excluídos

Configure **Delete Archived Items after days** para determinar por quantos dias os webhooks deletados ficam no arquivo antes de serem removidos permanentemente.

### 7.3 Configurações de log

| Configuração | Descrição | Padrão |
|---|---|---|
| **Number of log files to keep** | Quantidade de logs arquivados retidos | — |
| **Disk space threshold** | Threshold antes de rotacionar o log principal (valores em KB ou MB, ex.: `5 MB`) | `1 GB` |
| **Maximum log aging threshold** | Dias após os quais logs arquivados são deletados | — |
| **Remove Log Files** | Deleta todos os arquivos de log atuais | — |

Clique em **OK** para salvar as configurações.

---

## 8. Validação

### 8.1 Verificar o status do webhook

Na UI (`https://<hostname>:<port>/mfwebhookserver`), a coluna **Status** indica o estado de cada webhook:

| Status | Descrição |
|--------|-----------|
| *(vazio)* | Webhook não está ativo |
| **Running** | Webhook ativo e funcionando sem problemas |
| **Error** | Webhook ativo, mas com problema no Endpoint. Um processo verifica a disponibilidade do diretório monitorado e remove a suspensão quando o erro é corrigido |
| **Suspended** | Webhook ativo, mas o evento não é entregue após o número máximo de tentativas. Eventos continuam sendo consumidos e colocados na fila — são processados quando o webhook é reativado. Clique em **Suspended** para remover a suspensão manualmente |

### 8.2 Verificar os logs

Os logs estão localizados no diretório:

```
<Mainframe Webhook Server Root Directory>/logs/webhookLogs/
```

| Arquivo | Descrição |
|---------|-----------|
| `mfWebHookMain.log` | Log principal |
| `mfWebhookMain.%d{dd-MMM-yyyy-HH-mm}.%i.log.gz` | Logs arquivados (formato comprimido) |

O arquivo de configuração do servidor está em:

```
<Mainframe Webhook Server Root Directory>/conf/MFWebHookConfig.xml
```

### 8.3 Habilitar Debug Logs

Por padrão, o nível de log é `INFO`. Para alterar para DEBUG ou outro nível, modifique o parâmetro JVM no `catalina.sh`:

```bash
-Dmf.webhook.debug.level=DEBUG
```

Reinicie o Tomcat após a alteração.

### 8.4 Verificar o End-to-End Logging (E2E)

1. Execute uma ação de elemento (ex.: `ADD` ou `UPDATE`) em um ambiente configurado no logging.
2. Verifique se um arquivo de evento foi criado no diretório USS configurado no `TO PATH`.
3. Verifique nos logs do Webhook Server se o evento foi lido e enviado ao endpoint.
4. Verifique no sistema receptor (endpoint) se o payload foi recebido com o conteúdo correto (JSON ou XML).

### 8.5 Verificar o relatório EN$TROPT

Execute um job batch que inclua a instrução DD `EN$TROPT` para verificar as configurações de E2E Logging ativas no site.

---

## 9. Solução de Problemas

### 9.1 Mensagens de erro comuns

#### `WrongDirectoryPermissionsException`

| Campo | Detalhe |
|-------|---------|
| **Causa** | O usuário que executa o Tomcat não tem permissão adequada para o diretório monitorado |
| **Ação** | Garanta que o usuário do Tomcat tenha permissão de **leitura e escrita** no diretório raiz do Webhook Server e permissão de **leitura** nos arquivos de eventos dentro do diretório monitorado |

#### Webhook em status `Error`

| Campo | Detalhe |
|-------|---------|
| **Causa** | Problema de conectividade ou autenticação no endpoint (Payload URL) |
| **Ação** | Verifique se o endpoint está acessível. O servidor verifica automaticamente e remove o status de erro quando o endpoint voltar a estar disponível |

#### Webhook em status `Suspended`

| Campo | Detalhe |
|-------|---------|
| **Causa** | O evento não pôde ser entregue após o número máximo de tentativas (`-Dmf.webhook.retries.max`) |
| **Ação** | Resolva o problema no endpoint e clique em **Suspended** na UI para reativar. Os eventos na fila serão processados após a reativação |

### 9.2 Checklist de validação

- [ ] O CCS Apache Tomcat está em execução e a UI do Webhook Server está acessível.
- [ ] O arquivo WAR foi copiado para o diretório `webapps` (ou `webapps-javaee` para Tomcat 10).
- [ ] O Activity Logging (E2E) está habilitado e o parâmetro `E2ELOGMBR` aponta para o membro PARMLIB correto.
- [ ] O diretório USS do `TO PATH` existe e o Tomcat tem permissão de leitura.
- [ ] O webhook está com status **Running**.
- [ ] Um evento de teste foi gerado e o arquivo de evento foi criado no diretório monitorado.
- [ ] O log `mfWebHookMain.log` confirma que o evento foi lido e enviado.
- [ ] O endpoint receptor confirmou o recebimento do payload.

### 9.3 Gerenciar o arquivo (Archive) de webhooks

| Ação | Como fazer |
|------|-----------|
| **Visualizar** arquivos | Acesse a aba **Archived** na UI |
| **Arquivar** um webhook | Clique com botão direito no webhook → **Delete** |
| **Restaurar** um webhook | Clique com botão direito no webhook arquivado → **Restore** |
| **Deletar permanentemente** | Clique com botão direito no webhook arquivado → **Delete** |

---

## Referências

- Broadcom Endevor® 19.0 Documentation — `ca_endevor_v19.0.0.pdf` (págs. 361–367, 1809–1815)
- [Broadcom Support Portal](https://support.broadcom.com) — Endevor Integrations for DevOps (pacote com o arquivo `.war`)
- [Apache Tomcat SSL/TLS Configuration HOW-TO](https://tomcat.apache.org/tomcat-9.0-doc/ssl-howto.html)
