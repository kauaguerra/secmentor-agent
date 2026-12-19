# Checklist Prático de Codificação Segura

Use este checklist como conferência rápida durante revisões de código para garantir que nenhum ponto crítico passe despercebido.

## 1. Entradas e Banco de Dados
- [ ] Todas as entradas do usuário são validadas no **servidor** (tipo, tamanho, formato).
- [ ] Consultas SQL usam **queries parametrizadas / Prepared Statements** (sem concatenação de strings).
- [ ] Chamadas ao sistema operacional ou arquivos não concatenam entradas do usuário diretamente (evitar *Command Injection* e *Path Traversal*).

## 2. Autenticação e Sessão
- [ ] Senhas são armazenadas com **Argon2** ou **bcrypt** (nunca texto puro, MD5 ou SHA-1).
- [ ] Tokens/JWT possuem expiração definida e assinatura validada no servidor.
- [ ] Cookies de sessão usam `HttpOnly`, `Secure` e `SameSite`.
- [ ] Rotas de login e recuperação de senha possuem **rate limiting**.

## 3. Autorização (Controle de Acesso)
- [ ] Toda rota protegida verifica **quem é o usuário** (autenticação) e **se ele tem permissão** sobre aquele recurso específico (evitar IDOR/BOLA).
- [ ] Ações administrativas exigem verificação explícita de papel/perfil no back-end.

## 4. Saída Web e Cabeçalhos
- [ ] Dados exibidos no HTML passam por *escaping* automático ou sanitização (prevenção de XSS).
- [ ] Política de **CORS** permite apenas origens confiáveis (nunca `*` com credenciais).
- [ ] Cabeçalhos básicos de segurança estão configurados (`CSP`, `X-Content-Type-Options`, `HSTS`).

## 5. Segredos, Erros e Uploads
- [ ] Nenhuma chave de API, senha ou string de conexão está *hardcoded* no código ou no Git.
- [ ] Mensagens de erro retornadas ao usuário são genéricas (sem *stack trace* ou detalhes do banco).
- [ ] Uploads validam tipo real do arquivo, tamanho máximo e salvam fora da raiz executável.
