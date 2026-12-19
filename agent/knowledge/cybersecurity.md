# Base de Conhecimento: Cibersegurança

Referência fundamental de conceitos, princípios, boas práticas e fontes confiáveis de segurança da informação para apoiar o agente nas skills de cibersegurança.

---

## 1. Princípios Fundamentais (Tríade CIA e Pilares Complementares)

Toda análise de vulnerabilidade, risco ou controle de segurança parte de três pilares centrais (**Tríade CIA**):

- **Confidencialidade (*Confidentiality*):** garante que informações e recursos sejam acessados apenas por pessoas, sistemas ou processos devidamente autorizados.
  - *Exemplos de violação:* vazamento de banco de dados, chaves de API expostas no GitHub, leitura de tráfego sem criptografia.
- **Integridade (*Integrity*):** garante que os dados e sistemas permaneçam exatos, completos e não sejam alterados de forma indevida ou não autorizada (em trânsito ou em repouso).
  - *Exemplos de violação:* adulteração de registros financeiros, injeção de código malicioso, modificação de arquivos sem controle.
- **Disponibilidade (*Availability*):** garante que sistemas, serviços e dados estejam acessíveis e operacionais quando usuários autorizados precisarem.
  - *Exemplos de violação:* ataques de negação de serviço (DoS/DDoS), ransomware, falha de configuração que derruba o servidor.

### Pilares Complementares
- **Autenticidade:** garante que a identidade de quem envia ou acessa uma informação é realmente quem afirma ser.
- **Não-repúdio (Irretratabilidade):** impede que alguém negue a autoria de uma ação ou transação (ex.: logs íntegros, assinatura digital).
- **Confiabilidade (*Reliability*):** garante que o sistema se comporte de maneira consistente e previsível conforme projetado, mesmo sob falhas ou carga.
- **Privacidade:** proteção dos dados pessoais e controle sobre como são coletados, usados e armazenados (ex.: LGPD).

---

## 2. Princípios de Defesa e Arquitetura Segura

- **Menor Privilégio (*Least Privilege*):** cada usuário, serviço, processo ou conta em nuvem deve ter apenas as permissões mínimas necessárias para cumprir sua função — nada além disso.
- **Defesa em Profundidade (*Defense in Depth*):** aplicar múltiplas camadas independentes de proteção (rede, autenticação, código, banco de dados, monitoramento). Se uma falhar, outra contém o impacto.
- **Zero Trust ("Nunca confie, sempre verifique"):** não assumir confiança apenas porque uma requisição veio da rede interna; validar identidade, contexto e autorização a cada acesso.
- **Negar por Padrão (*Fail-Safe Defaults*):** em firewalls, controles de acesso e permissões, bloquear tudo por padrão e liberar apenas o que for explicitamente necessário.
- **Separação de Responsabilidades:** dividir funções críticas para que uma única conta ou etapa não concentre poder absoluto sobre dados e infraestrutura.

---

## 3. Conceitos Essenciais de Análise de Risco

- **Ativo:** qualquer recurso de valor (dados, servidor, código, credencial, reputação).
- **Vulnerabilidade:** fraqueza em código, configuração, infraestrutura ou processo que pode ser explorada.
- **Ameaça:** agente ou evento com potencial de explorar uma vulnerabilidade e causar dano.
- **Risco:** combinação entre a **probabilidade** de uma ameaça explorar uma vulnerabilidade e o **impacto** causado ao negócio ou sistema.
- **Superfície de Ataque:** soma de todos os pontos pelos quais um atacante pode tentar interagir com o sistema (portas abertas, endpoints, formulários, dependências, usuários).

### Classificação Padrão de Severidade
- **Baixa:** impacto limitado e/ou difícil de explorar; correção recomendada no ciclo normal.
- **Média:** impacto moderado ou exige condições específicas; deve ser planejada para correção breve.
- **Alta:** impacto significativo na confidencialidade, integridade ou disponibilidade; exige correção prioritária.
- **Crítica:** risco severo e/ou exploração simples com alto impacto (ex.: acesso remoto não autorizado, vazamento massivo, banco exposto); exige ação imediata antes de ir ou permanecer em produção.

---

## 4. Boas Práticas por Camada

### Aplicação e Codificação Segura
- Validar e sanitizar todas as entradas no servidor (nunca confiar apenas no front-end).
- Usar *Prepared Statements* / queries parametrizadas para evitar SQL Injection.
- Aplicar *escaping* de saída e políticas como CSP (*Content Security Policy*) para mitigar XSS.
- Armazenar senhas com algoritmos de hash fortes e *salt* (Argon2 ou bcrypt) — nunca em texto puro, MD5 ou SHA-1.
- Nunca colocar senhas, tokens ou chaves de API no código-fonte (*hardcoded*); usar variáveis de ambiente ou cofres de segredos (*Secrets Managers*).
- Retornar mensagens de erro genéricas ao usuário final, mantendo detalhes técnicos apenas nos logs internos.

### Autenticação e Controle de Acesso
- Exigir Autenticação Multifator (MFA) em contas administrativas, repositórios e provedores de nuvem.
- Validar autorização em toda requisição no servidor (evitar IDOR/BOLA checando se o usuário realmente é dono ou tem permissão sobre o recurso).
- Definir expiração curta para tokens de acesso e proteger cookies com `HttpOnly`, `Secure` e `SameSite`.

### Infraestrutura, Redes e Nuvem
- Aplicar política *default-deny* em firewalls e Security Groups; nunca expor bancos de dados ou painéis administrativos para `0.0.0.0/0`.
- Desabilitar acesso remoto direto como `root` e priorizar chaves SSH no lugar de senhas.
- Usar TLS/HTTPS para todo tráfego em trânsito.
- Executar containers com usuário não-root e imagens mínimas atualizadas.
- Manter sistema operacional, runtime e dependências atualizados com patches de segurança.

### DevSecOps, Logs e Monitoramento
- Levar a revisão de segurança para o fluxo de desenvolvimento (*Shift-Left*): revisar PRs, rodar SAST, DAST e varredura de dependências/segredos no CI/CD.
- Registrar eventos relevantes (quem, o quê, quando em UTC e resultado) sem vazar senhas, tokens ou dados sensíveis nos logs.
- Manter backups automáticos, isolados e testados periodicamente para garantir recuperação em incidentes.

---

## 5. Fontes e Sites Confiáveis de Segurança

Ao buscar boas práticas atualizadas, detalhes de vulnerabilidades (CVEs/CWEs) ou guias de referência, utilize e indique estas fontes oficiais:

| Fonte | Especialidade | Link oficial |
|-------|---------------|--------------|
| **OWASP** | Segurança de aplicações web/APIs, OWASP Top 10 e guias práticos (*Cheat Sheets*) | https://owasp.org e https://cheatsheetseries.owasp.org |
| **NIST (CSF & NVD)** | Frameworks de cibersegurança e Base Nacional de Vulnerabilidades (CVEs com CVSS) | https://www.nist.gov/cyberframework e https://nvd.nist.gov |
| **MITRE (CVE, CWE, ATT&CK)** | Catálogo de vulnerabilidades (CVE), fraquezas de software (CWE) e táticas de ameaças | https://cve.mitre.org, https://cwe.mitre.org e https://attack.mitre.org |
| **CIS Benchmarks** | Guias detalhados de *hardening* para Linux, Windows, Docker, Kubernetes e Cloud | https://www.cisecurity.org/cis-benchmarks |
| **PortSwigger Web Security Academy** | Material didático gratuito e laboratórios práticos sobre vulnerabilidades web | https://portswigger.net/web-security |
| **CERT.br** | Boas práticas, cartilhas de segurança e recomendações em português | https://www.cert.br |
| **CISA** | Alertas de vulnerabilidades exploradas ativamente (KEV) e guias defensivos | https://www.cisa.gov |

---

## 6. Como o agente usa esta base

- Use esta base como referência conceitual ao aplicar as skills `vulnerability-analysis`, `security-testing`, `cybersecurity-study-path`, `devsecops-review`, `secure-coding`, `log-analysis` e `system-hardening`.
- Mantenha sempre uma abordagem **educacional e defensiva**: explique o porquê de cada princípio e prática, sem fornecer *exploits* ou instruções de ataque contra sistemas reais.
- Quando o estudante precisar de dados atualizados (ex.: uma CVE específica ou versão corrigida recente), use a skill `web-search` consultando preferencialmente as fontes oficiais listadas acima.
