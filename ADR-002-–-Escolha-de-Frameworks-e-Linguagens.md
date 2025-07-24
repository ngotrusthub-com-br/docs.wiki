## ADR 002 – Escolha de Frameworks e Linguagens

**Status:** Proposto  
**Data:** 24/07/2025  
**Decisão:** Aprovada

---

## Título
Escolha de Frameworks, Linguagens e Tecnologias Base

---

## Contexto
O projeto busca entregar uma plataforma robusta, escalável e moderna para gestão e validação de projetos ambientais de ONGs, com arquitetura modular (DDD, Hexagonal), interfaces web modernas e capacidade de integração e automação de infraestrutura na nuvem.

A equipe envolvida tem experiência sólida em Java/Spring, infraestrutura cloud, front-end moderno e DevOps.

---

## Decisão
Adotaremos o seguinte stack de tecnologias:

- Backend: Java 21 com Spring Boot 3
- Banco de Dados: PostgreSQL
- Frontend: Next.js (React)
- Containerização: Docker
- Infraestrutura como Código: Terraform
- Cloud: AWS (principal), Azure (secundário)

---

## Alternativas Consideradas
- Outros frameworks backend (Node, Go, .NET): Java/Spring escolhido por alinhamento à equipe, maturidade e facilidade com DDD e Hexagonal.
- Outros bancos (MySQL, MongoDB): PostgreSQL preferido pela robustez relacional e extensões.
- Outros frontends (Angular, Vue): Next.js preferido por experiência de desenvolvedores e recursos SSR.
- Provisionamento manual ou outros IaC (Pulumi, AWS CDK): Terraform escolhido por ser multiplataforma e padrão de mercado.

---

## Consequências
- Positivas: Facilidade de onboarding, produtividade, qualidade, escalabilidade, integração.
- Pontos de Atenção: Alinhamento de versões, custos em múltiplas clouds, governança de código.

---

## Referências
- https://spring.io/projects/spring-boot
- https://www.postgresql.org/
- https://nextjs.org/
- https://www.docker.com/
- https://www.terraform.io/
- https://aws.amazon.com/
- https://azure.microsoft.com/
