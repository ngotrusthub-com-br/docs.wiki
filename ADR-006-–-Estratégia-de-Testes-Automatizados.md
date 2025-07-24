## ADR 006 – Estratégia de Testes Automatizados

**Status:** Proposto  
**Data:** 24/07/2025  
**Decisão:** Aprovada

---

## Título
Estratégia de Testes Automatizados para Plataforma Modular NGO Impact

---

## Contexto
O projeto adota arquitetura hexagonal com DDD e múltiplos módulos. Exige qualidade, segurança, rápida evolução e CI/CD.

---

## Decisão
- Unitários: JUnit 5, Mockito (regras, services, VOs, entidades)
- Integração: Spring Boot Test, Testcontainers, MockMVC/RestAssured
- BDD: Cucumber (Java), Gherkin (cenários de negócio/documentação viva)
- Contrato API: OpenAPI/Swagger, Spring Cloud Contract/Pact
- End-to-End: Cypress/Playwright (com frontend Next.js)
- Tudo automatizado em pipelines do GitHub Actions

---

## Alternativas Consideradas
- Só manual: rejeitado
- Só unitário: insuficiente para integração
- Só E2E: não cobre regras de negócio

---

## Consequências
- Positivas: Confiança, menos bugs, documentação viva, onboarding fácil
- Atenção: Monitorar tempo, evitar testes frágeis/dependentes, manter cenários BDD atualizados

---

## Referências
- https://junit.org/junit5/
- https://cucumber.io/docs/guides/10-minute-tutorial-java/
- https://testcontainers.com/
- https://spring.io/guides/gs/testing-web/
- https://docs.cypress.io/
- https://pact.io/
