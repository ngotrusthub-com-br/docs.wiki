## ADR 003 – Escolha de Mecanismo de Autenticação JWT

**Status:** Proposto  
**Data:** 24/07/2025  
**Decisão:** Aprovada

---

## Título
Adoção de Autenticação baseada em JWT (JSON Web Token)

---

## Contexto
A plataforma precisa autenticar usuários de diferentes perfis (ONG, avaliador, admin) e garantir acesso seguro e desacoplado às APIs.  
O sistema deve ser compatível com aplicações SPA (Next.js), escalável (stateless), e fácil de integrar com microsserviços ou sistemas externos no futuro.

Requisitos:
- Controle de sessão stateless (sem dependência de sessão no servidor)
- Suporte a múltiplos perfis de usuário e roles
- Integração com frontend moderno (Next.js)
- Facilidade para futuras integrações com provedores de identidade (OAuth, SSO)
- Padrão de mercado, com suporte a bibliotecas e ferramentas consolidadas

---

## Decisão
Utilizaremos JWT (JSON Web Token) como mecanismo padrão de autenticação e autorização nas APIs.

- Usuário realiza login, recebendo um JWT assinado (contendo claims como userId, role, expiração, etc.)
- As requisições subsequentes devem conter o token no header Authorization (Bearer)
- O backend (Spring Security) valida o JWT, extrai claims e aplica as regras de acesso
- Tokens terão expiração curta; refresh tokens podem ser usados para renovar sessões
- Não haverá estado de sessão no backend, facilitando escalabilidade horizontal e deploy em containers/cloud

---

## Alternativas Consideradas
- Sessão tradicional (JSESSIONID/Cookies): Rejeitado por acoplamento ao servidor, dificuldade de escalabilidade e integração SPA/mobile.
- OAuth/OIDC: Considerado para o futuro; JWT interno é suficiente no MVP.
- API Keys simples: Rejeitado pois não contempla autenticação por usuário.

---

## Consequências
- Positivas: Facilidade de integração, escalabilidade, pronto para evolução futura, segurança baseada em padrão aberto.
- Pontos de Atenção: Gerenciamento de chaves JWT, refresh tokens, monitoramento para tokens expirados ou uso fraudulento.

---

## Referências
- https://jwt.io/
- https://spring.io/guides/tutorials/spring-boot-oauth2/
- https://auth0.com/learn/json-web-tokens/
- https://datatracker.ietf.org/doc/html/rfc7519
