---
name: projeto-implantacao-banco
description: Detalhamento do projeto Versionamento e Automação de mudanças de banco de dados
version: 1.0.2
language: pt-BR
---

# Objetivo da skill
Detalhar o andamento e entregas realizadas do projeto Versionamento e Automação de mudanças de banco de dados

#	STACKEHOLDERS
-	GEMUL/SUGOT
-	GEARQ/SUGOT
-	SSI/NUSIF
-	SUPRO/GEINS
-	SUPRO/GESER
-	SUSIS


# Planejamento de Atividades

1.	FASE 1: DIAGNÓSTICO DETALHADO

1.1.	Atividade: Estudar o processo vigente

1.2.	Objetivo: Documentar formalmente fragilidades do processo atual, com análise de impacto e recomendações de melhoria

1.3.	Prazo: 37/07/2026

1.3.1.	Análise Documental

1.3.1.1.	Revisar MNP de Segurança da Informação

1.3.1.2.	Revisar MNP de Gestão de Mudança

1.3.1.3.	Revisar MNP de Padrões de Banco de Dados

1.3.1.4.	Analisar formulário de solicitação de script

1.3.1.5.	Analisar fluxos SVN + ITSM

1.3.1.6.	Entregável: Documentação do estado atual

1.3.2.	Entrevistas

1.3.2.1.	SSI/NUSIF

1.3.2.2.	GEMUL

1.3.2.3.	SUPRO/GEINS

1.3.2.4.	SUSIS

1.3.2.5.	Entregável: Documentação do estado atual atualizada com sessão sobre entrevistas

1.3.3.	Análise de conformidade

1.3.3.1.	Aderência ao processo de mudança ITIL

1.3.3.2.	Avaliar requisitos da gestão de mudança com base na ISO 20000-1

1.3.3.3.	Avaliar controles de acesso e trilha de auditoria com base na ISO 27001

1.3.3.4.	Avaliar Segregação de Funções

1.3.3.5.	Avaliar completude e rastreabilidade da trilha de auditoria

1.3.3.6.	Entregável: Documentação do estado atual atualizada com sessão sobre conformidade

1.3.4.	Identificar e validar fragilidades

1.3.4.1.	Avaliar duplicidade de diretrizes entre manuais

1.3.4.2.	Problema de formulário PDF

1.3.4.3.	Armazenamento disperso e redundante SVN, formulário

1.3.4.4.	Acesso limitado ao formulário

1.3.4.5.	Auditoria manual ou incompleta

1.3.4.6.	Falta de automatização

1.3.4.7.	Verificar outras fragilidades

1.3.4.8.	Preparar relatório de fragilidades

1.3.4.9.	Entregável: Documentação do estado atual atualizada com sessão sobre fragilidades

3.	FASE 2: PROSPECCÃO TECNOLÓGICA
   
2.1.	Atividade: Avaliar técnicas e tecnologias

2.2.	Prazo: 31/12/2026

2.3.	Objetivo: pesquisar e comparar soluções tecnológicas que suportam o processo integrado de mudanças em banco de dados com melhor prática do mercado

2.4.	Catálogo de Soluções por componente

2.4.1.	Formulário/Solicitação

2.4.2.	Repositório de Scripts

2.4.3.	Automação de fluxo

2.4.4.	Trilha de auditoria

2.4.5.	Esteira de implantação

2.4.6.	Entregável: planilha com alternativas analisadas comparando com solução atual

2.5.	Realizar pesquisa e análise detalhada das soluções

2.5.1.	Integração ITSM / formulário/ solicitação

2.5.1.1.	Suporta fluxos automatizados?

2.5.1.2.	Permite aprovação múltiplas?

2.5.1.3.	Gera RDM automaticamente?

2.5.1.4.	Permite auditar processo?

2.5.2.	Repositório git

2.5.2.1.	Definir estrutura de grupos e projetos

2.5.2.2.	Definir estrutura de branch

2.5.2.3.	Definir fluxo de versionamento de objetos de banco de dados

2.5.2.4.	Avaliar migração SVN > GIT para manter histórico

2.5.3.	Automação CI/CD

2.5.3.1.	Avaliar integração com ferramentas de banco de dados

2.5.3.2.	Avaliar rollback automatizado com cada ferramenta

2.5.3.3.	Avaliar logs de execução

2.5.3.4.	Avaliar processo de testes ou aprovação automática de merge quests

2.5.4.	Trilha de auditoria (log centralizado)

2.5.4.1.	Coletar logs/registros de todas fontes (banco de dados, ITSM, git, CI/CD)?

2.5.4.2.	Retenção 5 anos?

2.5.4.3.	Busca e relatórios em tempo real?

2.5.4.4.	Alertas de anomalias (execução fora da janela)?

2.5.5.	Avaliação de mercado

2.5.5.1.	Pesquisar melhores práticas (5 organizações similares)

2.5.5.2.	Stack tecnológica utilizada

2.5.5.3.	Identificar lições aprendidas

2.5.5.4.	Levantar tempo de implantação

2.5.5.5.	Identificar ganhos

2.5.5.6.	Criar relatório da análise de mercado

2.5.6.	Prototipagem / Prova de conceito para os 3 principais candidatos

2.5.6.1.	Setup de ambiente de teste

2.5.6.2.	Integração ITSM

2.5.6.3.	Teste fluxo completo (5 scripts)

2.5.6.4.	Teste da trilha de auditoria

2.5.6.5.	Documentação das provas de conceito e resultados obtidos

2.5.7.	Análise financeira

2.5.7.1.	Analisar custo de licenciamento

2.5.7.2.	Analisar custo de suporte

2.5.8.	Go-live

2.5.8.1.	Comunicado oficial

2.5.8.2.	Go-live (1 semana acompanhamento)

2.5.8.3.	Fall-back para fluxo atual em caso de problemas

2.5.8.4.	Validação/feedback com stackeholders

2.5.8.5.	Corte do fluxo atual

2.5.9.	Entregáveis

2.5.9.1.	Catálogo de soluções com análise detalhada

2.5.9.2.	Avaliação de mercado

2.5.9.3.	Análise financeira

2.5.9.4.	Relatórios das provas de conceito

2.5.9.5.	Recomendação

3.	FASE 3: IMPLEMENTAÇÃO TÉCNICA
   
3.1.	Atividade: Construir/adquirir e implantar solução
  	
3.2.	Objetivo: implantar a solução selecionada em produção com todos os controles, integrações e treinamento necessário

3.3.	Design detalhado

3.3.1.	Integração do git com processo de solicitação

3.3.2.	Integração do processo de solicitação com ITSM

3.3.3.	Integração com ferramenta de auditoria

3.3.4.	Automação de implantação e rollback

3.4.	Implementação

3.4.1.	Aquisição/licenciamento -> contrato assinado ou open source ou usar ferramentas existentes

3.4.2.	Setup de infraestrutura -> ambientes prontos

3.4.3.	Implementação de integrações -> integrações testadas

3.4.4.	Migração SVN>Git > artefatos migrados

3.4.5.	Configuração de CI/CD -> pipelines testados

3.4.6.	Integração de auditoria -> auditoria testada

3.5.	Testes e validação

3.5.1.	Teste de funcionalidade -> rdms processadas sem erro

3.5.2.	Teste de trilha de auditoria -> 100% de ações registradas

3.5.3.	Teste de rollback -> scripts revertidos com sucesso

3.5.4.	Teste de integração -> solicitações registradas e rdms criadas

3.5.5.	Teste de usabilidade -> formulários intuitivos

3.5.6.	Teste de aceitação -> stakeholders aprovaram todas etapas

3.6.	Treinamento

3.6.1.	Guias, apresentações, vídeos

3.6.2.	Documentação oficial

3.6.3.	Feedbacks pós-treinamento

4.	FASE 4: FORMALIZAÇÃO
   
4.1.	Atividade: Desenhar e formalizar a evolução do processo

4.2.	Objetivo: Documentar formalmente o novo processo integrado em um único MNP unificado e atualizar os demais MNPs

4.3.	Desenho do processo integrado

4.3.1.	Desenhar fluxo git -> itsm -> rdm

4.3.2.	Desenhar fluxo de auditoria

4.3.3.	Desenhar processo de implantação

4.4.	Consolidação de MNPs

4.4.1.	Remover regras dos mnps atuais e criar um novo unificado?

4.4.2.	Adaptar regras dos mnps atuais e criar mnp que integra processos?

4.5.	Aprovação e publicação de mnps

# Andamento

## Fase 1

Os manuais foram analisados, as entrevistas foram feitas, foi feita comparação com o COBIT, ITIL e ISO, por fim foi elaborado o relatório abaixo com todos os pontos levantados.

https://raw.githubusercontent.com/thiagofdso/banpara-skills/refs/heads/main/projeto-implantacao-banco/Parecer_sobre_Processos_de_Implantação_de_Banco_de_Dados.pdf

## Fase 2

Na fase dois fiz uma pesquisa e comparação de ferramentas de mercado para versionar mudançcas de banco de dados no arquivo abaixo.

https://raw.githubusercontent.com/thiagofdso/banpara-skills/refs/heads/main/projeto-implantacao-banco/Analise_de_Ferramentas_de_Implantação_de_Banco_de_dados.pdf

Selecionamos flyway, liquibase e SQL Server Data Tools para realizar provas de conceito e foi criada o relatório abaixo.

https://raw.githubusercontent.com/thiagofdso/banpara-skills/refs/heads/main/projeto-implantacao-banco/PROVA_DE_CONCEITO_FERRAMENTAS_DE_IMPLANTAÇÃO_DE_BANCO_DE_DADOS.pdf

Fiz uma pesquisa em sites de contratos do governopara fazer a	Análise financeira, Análise de custo de licenciamento e Análise de custo de suporte, mas não encontrei nenhum contrato, então vou considerar os preços de mercado leantados no relatório da prova de conceito.


### Resultado da prospecção tecnológica

A solução SQL Server Data Tools (SSDT) foi adotada para o versionamento e automatização das mudanças de banco de dados SQL Server.

### Entregas realizadas

#### Esteira de criação de projetos SSDT

Foi desenvolvida uma esteira automatizada para criação de projetos de banco de dados a partir da estrutura existente em produção.

A esteira contempla as seguintes etapas:

1. Identificação do banco de dados de origem.
2. Extração dos objetos de banco de dados utilizando SqlPackage.
3. Criação do projeto SSDT.
4. Geração do Jenkinsfile.
5. Criação do projeto no GitLab.
6. Envio dos arquivos gerados para o repositório.
7. Execução da esteira de build no Jenkins.
8. Geração da versão inicial 1.0.0 do projeto de banco de dados.

#### Esteira de build e validação de qualidade

Foi desenvolvida uma esteira de build para os projetos SSDT, contemplando validações automatizadas durante os merge requests.

As validações atualmente implementadas contemplam:

- Adequação dos nomes dos objetos aos padrões de nomenclatura de banco de dados.
- Verificação da existência de comentários nos objetos de banco de dados.

Essas validações incorporam controles de qualidade ao fluxo de desenvolvimento, permitindo identificar inconformidades antes da integração das alterações ao repositório.

### Resultados alcançados

- Versionamento da estrutura dos objetos de banco de dados utilizando Git.
- Automatização da criação de projetos SSDT.
- Geração automatizada da versão inicial dos projetos.
- Incorporação de validações de qualidade ao processo de build.
- Padronização da estrutura dos projetos de banco de dados.

### Decisão arquitetural relacionada ao Octopus

A adoção dos projetos SSDT tornou redundante a funcionalidade de versionamento reativo de objetos de banco de dados originalmente prevista no projeto Octopus.

Em razão dessa sobreposição de funcionalidades, o projeto Octopus foi arquivado.

Permanece em avaliação a possibilidade de aproveitamento da funcionalidade de auditoria de alterações DDL do Octopus, para identificação e rastreabilidade de alterações realizadas diretamente nos bancos de dados.

### Situação da fase 2

As atividades de prospecção tecnológica e as entregas descritas foram realizadas.

O projeto avançou para a Fase 3 - Implementação técnica.

A formalização do encerramento da fase e o aceite das evidências devem ser confirmados no acompanhamento do projeto.



## Fase 3 - Implementação técnica

### Status

Em execução.

### Objetivo

Implementar o processo de implantação automatizada dos artefatos de banco de dados gerados pelos projetos SSDT, utilizando SqlPackage e observando os requisitos de segurança, gestão de mudanças e rastreabilidade.

### Atividade em andamento

Integração da esteira de implantação de banco de dados com o cofre de senhas corporativo.

A implantação dos artefatos DACPAC deve utilizar credenciais de banco de dados obtidas de forma segura por meio da integração com o cofre de senhas.

### Requisito de segurança

A equipe de segurança estabeleceu como requisito a utilização de rotação de senhas para as credenciais utilizadas na implantação de banco de dados.

### Problema identificado

Durante uma simulação de implantação utilizando SqlPackage, foi realizada a rotação da senha da credencial utilizada no processo.

Foi constatado que a rotação da senha durante a implantação interrompe a execução do processo.

Esse comportamento representa um risco para a confiabilidade da implantação automatizada, podendo resultar em falhas, necessidade de reprocessamento e inconsistências, dependendo do estado da execução no momento da interrupção.

### Proposta de solução

Avaliar a possibilidade de realizar a rotação de senha sob demanda, por meio de uma API disponibilizada pela solução corporativa de gerenciamento de credenciais.

A proposta consiste em coordenar a rotação de senha com o ciclo de execução da esteira de implantação, realizando a rotação após o encerramento da utilização da credencial pelo processo.

Fluxo proposto:

1. Obter a credencial de implantação no cofre de senhas.
2. Executar a implantação do artefato DACPAC utilizando SqlPackage.
3. Registrar e validar o resultado da implantação.
4. Encerrar a utilização da credencial.
5. Acionar a rotação de senha por meio de API.
6. Validar e registrar o resultado da rotação.

A proposta depende de análise e aprovação da equipe de segurança.

### Dependência e impedimento atual

Aguardando posicionamento da equipe de segurança quanto à viabilidade da rotação de senha via API e à possibilidade de coordenar a rotação com o período de execução das implantações.

### Riscos identificados

| Risco | Impacto | Tratamento proposto |
|---|---|---|
| Rotação de senha durante a implantação | Interrupção do processo | Coordenar o ciclo de rotação com a execução da implantação. |
| Falha na rotação após a implantação | Descumprimento do requisito de segurança | Definir mecanismo de tratamento de falhas e alertas. |
| Implantações simultâneas utilizando a mesma credencial | Interrupção de outras implantações | Avaliar isolamento de credenciais ou controle de concorrência. |
| Indisponibilidade do cofre ou da API de rotação | Impossibilidade de obter ou rotacionar credenciais | Definir tratamento de indisponibilidade e contingência. |
| Exposição de credenciais nos logs | Comprometimento da segurança | Aplicar mascaramento e controles de acesso. |

### Próximas atividades

- [ ] Obter posicionamento da equipe de segurança.
- [ ] Validar a disponibilidade de API para rotação de senhas.
- [ ] Definir o modelo de autenticação e autorização para acionamento da API.
- [ ] Definir como impedir a rotação durante implantações ativas.
- [ ] Definir estratégia de controle de concorrência.
- [ ] Implementar a obtenção segura das credenciais na esteira.
- [ ] Implementar o acionamento da rotação após a implantação.
- [ ] Definir o comportamento em caso de falha, cancelamento ou interrupção da implantação.
- [ ] Definir o tratamento de falhas na rotação.
- [ ] Realizar testes integrados.
- [ ] Documentar os resultados e validar a solução com a equipe de segurança.

### Critérios de conclusão da atividade

- Credenciais obtidas de forma segura a partir do cofre de senhas.
- Implantação do DACPAC executada sem interrupções causadas pela rotação.
- Rotação de credenciais realizada conforme política aprovada pela equipe de segurança.
- Tratamento de falhas e implantações concorrentes validado.
- Evidências de execução e rotação disponíveis para auditoria.
- Aprovação da solução pela equipe de segurança.

### Registro de decisões

| Decisão | Situação |
|---|---|
| Utilização de SSDT para versionamento dos objetos | Adotada |
| Utilização de SqlPackage para implantação dos artefatos DACPAC | Adotada |
| Arquivamento do projeto Octopus | Realizado |
| Aproveitamento da funcionalidade de auditoria do Octopus | Em avaliação |
| Rotação de senhas via API após a implantação | Proposta, aguardando análise |

# Resumo executivo

- Data de referência: 26/11/2026.
- Status: Em execução.
- Fase atual: Fase 3 - Implementação técnica.
- Solução tecnológica adotada: SQL Server Data Tools (SSDT).
- Ferramenta de implantação: SqlPackage.
- Formato do artefato: DACPAC.
- Repositório de código: GitLab.
- Orquestração de esteiras: Jenkins.
- Atividade atual: Integração da esteira de implantação com o cofre de senhas.
- Dependência atual: Posicionamento da equipe de segurança sobre a estratégia de rotação de credenciais.
- Apontamento de auditoria: GEMUD-PO-T005_02.
- Ação do PDTI: CL01.01-SUGOT25.
