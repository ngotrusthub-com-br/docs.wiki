## ADR 004 – Refresh Token, OAuth2 e Práticas com Spring Security

**Status:** Proposto  
**Data:** 24/07/2025  
**Decisão:** Aprovada

---

## Título
Mecanismos de Refresh Token, OAuth2 e Boas Práticas de Autenticação no Spring Security

---

## Contexto
A plataforma precisará:
- Permitir sessões longas com segurança (refresh token)
- Pronta para integração OAuth2/OIDC
- Gerenciamento seguro via Spring Security

---

## Decisão
- JWT Access Token: Curta duração (15-30min)
- Refresh Token: Longa duração (7-30 dias), seguro, idealmente em httpOnly cookie
- Fluxo: login, emissão de ambos, renovação com refresh, revogação possível
- OAuth2/OIDC: Preparar para futura integração
- Boas práticas: chaves protegidas, filtros customizados, roles via claims, endpoints documentados, monitoramento de uso de refresh, CORS seguro

---

## Alternativas Consideradas
- Só access token longo: Risco em caso de vazamento
- Sessão tradicional: Não escalável
- OAuth2/OIDC desde início: Overhead para MVP

---

## Consequências
- Positivas: Menos logins, mais segurança, pronto para SSO/OIDC, fácil integração com frontend
- Pontos de Atenção: Armazenamento seguro de refresh, blacklist/controle, cuidado extra com XSS/CSRF

---

## Referências
- https://spring.io/guides/tutorials/spring-boot-oauth2/
- https://www.oauth.com/oauth2-servers/access-tokens/refreshing-access-tokens/
- https://auth0.com/docs/secure/tokens/refresh-tokens
- https://datatracker.ietf.org/doc/html/rfc6749
