## ADR 001 – Arquitetura do Projeto NGO Trusthub

**Status:** Proposto  
**Data:** 24/07/2025  
**Decisão:** Aprovada

---

## Título
Escolha da Arquitetura: Monolito Modular Hexagonal com DDD

---

## Contexto
O projeto tem como objetivo criar uma plataforma colaborativa para ONGs cadastrarem, acompanharem e validarem projetos ambientais, conectando avaliadores, administradores e instituições, promovendo impacto social, rastreabilidade e transparência.

Há requisitos de:
- Facilidade de evolução do sistema
- Separação clara de responsabilidades e domínios de negócio
- Facilidade para testes e manutenção
- Infraestrutura inicial enxuta, mas pronta para escalar e evoluir
- Integração com serviços externos (notificações, upload, autenticação etc.)
- MVP rápido, mas com possibilidade de modularização futura

---

## Decisão
Adotaremos arquitetura hexagonal (Ports & Adapters) dentro de um monolito modular, organizado por domínios (DDD), devido aos seguintes fatores:
- Permite clara separação entre núcleo de negócio e detalhes de infraestrutura
- Facilita testes unitários, integração e automatização de cenários BDD
- Permite evolução para microsserviços no futuro, caso necessário, sem reescrever o core
- Modularização baseada em bounded contexts (projeto, ONG, usuário, avaliação etc.)
- Simples de implementar usando Spring Boot, mas aberta a outras linguagens (Go)
- Reduz sobrecarga operacional no início (infraestrutura monolítica)
- Facilita onboarding de novos devs, documentação e governança do domínio

---

## Alternativas Consideradas
- Microsserviços desde o início:  
  Não escolhido devido à sobrecarga inicial de complexidade operacional e infraestrutura. MVP e equipe pequena não justificam.
- Monolito clássico (sem modularização):  
  Não escolhido pois dificulta manutenção e separação de domínios, aumentando risco de código espaguete.
- Arquitetura em camadas tradicional:  
  Rejeitado para evitar mistura entre domínio de negócio e infraestrutura, dificultando testes e mudanças.

---

## Consequências
- Positivas:
  - Mais agilidade no MVP, onboarding e evolução incremental
  - Facilidade de testes e integração (com BDD, Gherkin)
  - Base sólida para refatoração futura e extração de microsserviços
  - Estrutura de pacotes clara, alinhada a DDD e responsabilidades de negócio
- Negativas/Pontos de atenção:
  - Possível risco de acoplamento entre módulos se não houver disciplina
  - Modularidade exige governança e documentação contínua
  - Eventual refatoração para microsserviços poderá exigir ajustes em integrações

---

## Referências
- Evans, Eric. Domain-Driven Design: Tackling Complexity in the Heart of Software
- Alistair Cockburn, Hexagonal Architecture
- ThoughtWorks Tech Radar: Modular Monoliths
