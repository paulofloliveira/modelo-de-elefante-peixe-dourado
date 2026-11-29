<!-- Copyright 2026 Google LLC. SPDX-License-Identifier: Apache-2.0 -->

# Tratamento de dados do EGM

O EGM é um conjunto de skills, instruções de revisores e fluxos de documentação local. O pacote
de runtime não opera um serviço hospedado, banco de dados, cliente de analytics nem endpoint de
telemetria. Ele não exige uma conta ou credenciais separadas do EGM.

## Entradas e saídas

O assistente do host lê os arquivos do projeto, os documentos de design, os prompts e o contexto
de revisão fornecidos para a tarefa selecionada. Essas entradas podem conter informações pessoais
ou confidenciais. Forneça apenas os arquivos necessários para a revisão.

O EGM grava briefs, documentos de design, arquivos README e relatórios de revisão no workspace do
usuário ou no armazenamento de artefatos do host. As saídas podem repetir informações das
entradas. Os arquivos locais permanecem até que o usuário os exclua; o EGM não aplica um período
de retenção automático.

## Processamento e serviços externos

O host selecionado processa prompts, arquivos, respostas do modelo e atividade dos agentes de
acordo com as configurações de conta, os termos e a política de privacidade do próprio host. As
chamadas nativas de agentes usam a conta do usuário no host. O EGM não controla a retenção de
transcrições, artefatos, backups nem do provedor do modelo pelo host.

O bootstrap pode executar comandos locais de descoberta e um formatador já configurado no
projeto. Um formatador, ou outro comando do projeto aprovado pelo usuário, pode contatar um
registro de pacotes ou outro serviço. Inspecione e autorize esses comandos pelos controles de
permissão do host. O runtime do EGM não declara nenhum servidor MCP e não instala nenhum hook de
aprovação de permissões.

## Ferramentas de desenvolvimento

O repositório de código-fonte também contém testes de integração opcionais. Quando explicitamente
habilitados, eles invocam CLIs dos hosts e inspecionam transcrições produzidas pelas próprias
sessões de teste para verificar o isolamento dos revisores. Eles são excluídos dos pacotes de
release do runtime. O site e as ferramentas de desenvolvimento também são excluídos.

## Perguntas

Use o [rastreador de issues](https://github.com/google/elephant-goldfish-model/issues) para
perguntas gerais. Não inclua credenciais, documentos privados ou dados pessoais em relatórios
públicos. Este aviso descreve o fluxo de dados do plugin; ele não substitui as políticas de
privacidade do host ou dos serviços que o usuário acionar.
