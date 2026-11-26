---
name: projetos
description: Contexto dos projetos em andamento
version: 1.0.1
language: pt-BR
---


## Objetivo da skill

Fornecer contexto estruturado sobre o portfólio de projetos, contemplando objetivos, situação atual, entregas realizadas, decisões arquiteturais, dependências, riscos e próximas atividades.

## Situação consolidada dos projetos

Data de referência: 26/11/2026.

| Projeto | Status | Situação atual |
|---|---|---|
| Octopus | Arquivado | Versionamento substituído pelo uso de projetos SSDT. Funcionalidade de auditoria em avaliação. |
| Versionamento e Automação de Mudanças de Banco de Dados | Em execução | Fase 3 - Implementação técnica. Integração com cofre de senhas e definição da estratégia de rotação de credenciais. |

## Projeto 01 Octopus

### Objetivo original

Implementar uma solução de versionamento reativo de objetos de banco de dados SQL Server, utilizando o GitLab como repositório, com mecanismos de baseline e processamento incremental de alterações DDL.

### Status atual

ARQUIVADO.

Foram criadas as bases de dados, os usuários e a integração com o cofre de senhas necessários à implantação em produção, restando a implantação do sistema.

O projeto foi arquivado em razão da evolução do projeto de Versionamento e Automação de Mudanças de Banco de Dados, que passou a utilizar projetos SQL Server Data Tools (SSDT) para versionar os objetos de banco de dados.

A manutenção da funcionalidade de auditoria de alterações DDL do Octopus encontra-se em avaliação, considerando sua capacidade de registrar alterações realizadas diretamente nos bancos de dados.

### Detalhamento do projeto

[Projeto Octopus](../projeto-octopus/SKILL.md)

## Projeto 02 Versionamento e Automação de Mudanças de Banco de Dados

### Objetivo

Implementar o versionamento e a automatização de mudanças de banco de dados, garantindo padronização, rastreabilidade, replicabilidade e integração com os processos de gestão de mudanças.

### Status atual

EM EXECUÇÃO - FASE 3: IMPLEMENTAÇÃO TÉCNICA.

Foi desenvolvida uma esteira de automação para criação de projetos SSDT a partir da estrutura de bancos de dados existentes em produção, incluindo a criação de repositório GitLab, Jenkinsfile e geração da versão inicial 1.0.0.

A esteira de build realiza validações automatizadas durante os merge requests, verificando a aderência aos padrões de nomenclatura e a existência de comentários nos objetos de banco de dados.

### Atividade atual

Integração da implantação de artefatos DACPAC, utilizando SqlPackage, com o cofre de senhas corporativo.

### Impedimento atual

A equipe de segurança estabeleceu a rotação de senhas como requisito.

Em simulação realizada, foi identificado que a rotação de senha durante a execução da implantação interrompe o processo.

Foi proposta a realização da rotação de senha via API ao final de cada implantação.

Aguardando análise e posicionamento da equipe de segurança.

### Próxima atividade

Validar a viabilidade técnica e de segurança da rotação de credenciais via API e, após aprovação, implementar e testar a integração na esteira de implantação.

### Detalhamento do projeto

[Versionamento e Automação de Mudanças de Banco de Dados](../projeto-implantacao-banco/SKILL.md)
