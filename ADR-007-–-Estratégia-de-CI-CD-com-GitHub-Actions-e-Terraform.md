## ADR 007 – Estratégia de CI/CD com GitHub Actions e Terraform

**Status:** Proposto  
**Data:** 24/07/2025  
**Decisão:** Aprovada

---

## Título
Automação de Integração Contínua (CI) e Entrega Contínua (CD) com GitHub Actions e Terraform

---

## Contexto
O projeto utiliza infraestrutura moderna, multi-cloud (AWS/Azure), aplicações containerizadas (Docker) e código no GitHub.

---

## Decisão
- GitHub Actions: pipelines de build, teste e deploy
- Terraform: provisionamento/versionamento da infraestrutura AWS/Azure
- Pipelines: build Docker (Spring Boot/Next.js), testes, Terraform init/plan/apply, revisão obrigatória por PR, publish Docker, deploy nos serviços cloud, ambientes separados por workflow
- Segurança: GitHub Secrets, AWS Secrets Manager, runners com permissão mínima, OIDC quando possível
- Auditoria: logs de pipelines, versionamento dos apply do Terraform

---

## Alternativas Consideradas
- Jenkins/GitLab CI: evitar setup/admin extra
- Provisionamento manual: rejeitado para garantir rastreabilidade

---

## Consequências
- Positivas: releases e infraestrutura rápidas, menos erro manual, rastreamento, rollback, alinhamento DevOps
- Pontos de Atenção: custos em ambientes temporários, gestão de segredos, monitoramento dos runners

---

## Referências
- https://docs.github.com/pt/actions
- https://developer.hashicorp.com/terraform/docs/cli/run
- https://docs.aws.amazon.com/codepipeline/latest/userguide/tutorials-github-actions.html
- https://learn.microsoft.com/en-us/azure/developer/github/github-actions
