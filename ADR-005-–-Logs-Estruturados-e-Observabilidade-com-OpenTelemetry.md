## ADR 005 – Logs Estruturados e Observabilidade com OpenTelemetry

**Status:** Proposto  
**Data:** 24/07/2025  
**Decisão:** Aprovada

---

## Título
Estratégia de Logs Estruturados e Observabilidade com OpenTelemetry

---

## Contexto
A plataforma atenderá múltiplos perfis de usuários, sendo essencial garantir rastreabilidade, auditoria e observabilidade do sistema, tanto para desenvolvimento quanto produção.

---

## Decisão
- Logs Estruturados: JSON, com contexto (userId, requestId, action, status, etc)
- SLF4J + Logback no Spring Boot, formato estruturado
- OpenTelemetry: padrão para tracing, métricas, logs. Instrumentação automática/manual
- Exportação: OTLP para AWS CloudWatch, Azure Monitor, Grafana, ELK
- Contexto distribuído: requestId/correlationId propagado entre frontend, backend e integrações
- Integração de exporters, dashboards, alertas para eventos críticos

---

## Alternativas Consideradas
- Logs plano: rejeitado
- Ferramentas isoladas (Zipkin, Jaeger): preferido padrão aberto do OpenTelemetry

---

## Consequências
- Positivas: Observabilidade ponta-a-ponta, troubleshooting, integração fácil, dashboards e automação
- Pontos de Atenção: Instrumentação inicial, governança de campos, custos em serviços cloud/log analytics

---

## Referências
- https://opentelemetry.io/docs/instrumentation/java/
- https://spring.io/projects/spring-cloud-sleuth
- https://grafana.com/solutions/opentelemetry/
- https://docs.aws.amazon.com/pt_br/AmazonCloudWatch/latest/monitoring/CloudWatch-OpenTelemetry-Agent.html
- https://www.elastic.co/what-is/opentelemetry
