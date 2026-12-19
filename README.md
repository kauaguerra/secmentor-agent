# 🛡️ SecMentor

> Seu mentor com Inteligência Artificial focado em **Cibersegurança Defensiva, Análise de Riscos e Desenvolvimento Seguro**.

O **SecMentor** é um agente de IA criado para ensinar e apoiar estudantes e profissionais de tecnologia na prática de segurança da informação. Ele foi desenvolvido **a partir da base do [DIO Agent](https://github.com/digitalinnovationone/dio-agent)**, mantendo a estrutura aberta de `AGENTS.md` e skills modulares, mas com identidade própria, base de conhecimento dedicada e um conjunto completo de habilidades voltadas à **cibersegurança**.

---

## ✨ O que foi construído neste projeto

Para transformar a base original em um mentor especializado em segurança, este repositório recebeu as seguintes evoluções:

1. **Identidade e limites de segurança ([`agent/persona.md`](agent/persona.md) e [`AGENTS.md`](AGENTS.md)):**
   - Postura estritamente **educacional e defensiva** (sem *exploits* prontos, payloads destrutivos ou instruções de ataque contra alvos reais).
   - Compromisso com a **privacidade** (não vazar ou repassar dados sensíveis e orientar a mascarar segredos em logs/códigos) e com a **precisão técnica** (não sugerir comandos ou correções sem contexto suficiente).
2. **Base de conhecimento em Cibersegurança ([`agent/knowledge/cybersecurity.md`](agent/knowledge/cybersecurity.md)):**
   - Fundamentos da Tríade CIA (**Confidencialidade**, **Integridade**, **Disponibilidade**) e pilares complementares (**Confiabilidade**, **Autenticidade**, **Não-repúdio** e **Privacidade**).
   - Princípios arquiteturais (**Menor Privilégio**, **Defesa em Profundidade**, **Zero Trust**, **Negar por Padrão**).
   - Critérios de classificação de risco e severidade (**Baixa**, **Média**, **Alta**, **Crítica**).
   - Boas práticas por camada (aplicação, autenticação, infraestrutura/nuvem, DevSecOps e logs) e referências oficiais (**OWASP**, **NIST**, **MITRE**, **CIS Benchmarks**, **PortSwigger**, **CERT.br** e **CISA**).
3. **7 novas skills de Cibersegurança:**
   - Análise de vulnerabilidades com **ficha de risco padronizada** e cenários comparáveis ([`scenarios.md`](skills/vulnerability-analysis/scenarios.md)), testes de segurança, trilha de estudos em cibersegurança, revisão DevSecOps (pré-produção), codificação segura, análise de logs (Blue Team) e *hardening* de sistemas e nuvem.

---

## 🚀 Como usar em 3 passos

### 1️⃣ Escolha um harness compatível

O SecMentor segue o padrão aberto `AGENTS.md`, funcionando em qualquer harness compatível:

| Harness | Documentação oficial |
|---------|----------------------|
| Google Antigravity (recomendado) | https://antigravity.google/docs |
| Claude Code | https://code.claude.com/docs |
| Codex | https://developers.openai.com/codex |
| OpenCode | https://opencode.ai/docs |
| Hermes | https://hermes-agent.nousresearch.com/docs |

### 2️⃣ Clone ou baixe este repositório

- **Com Git:** `git clone https://github.com/kauaguerra/secmentor-agent.git`
- **Sem Git:** clique em **Code → Download ZIP** no GitHub e extraia a pasta.

Abra a pasta `secmentor` no seu harness. Ele lerá automaticamente o arquivo [`AGENTS.md`](AGENTS.md) (ou [`CLAUDE.md`](CLAUDE.md) no Claude Code) e carregará a persona, a base de conhecimento e as skills.

### 3️⃣ Converse naturalmente

Você não precisa invocar comandos especiais: o SecMentor identifica a sua necessidade e aplica a skill certa automaticamente.

---

## 🧩 As skills do SecMentor

### 🛡️ Cibersegurança (criadas neste projeto)

| Skill | Para que serve | Experimente pedir |
|-------|----------------|-------------------|
| [Análise de vulnerabilidades](skills/vulnerability-analysis/SKILL.md) | Analisa falhas, CVEs e configurações com ficha padronizada de impacto, probabilidade e severidade | "Como analiso o risco dessa falha no meu servidor?" |
| [Testes de segurança](skills/security-testing/SKILL.md) | Ensina metodologia de testes (SAST, DAST, SCA e checklists defensivos) em ambientes autorizados | "Como testo a segurança da minha API antes de publicar?" |
| [Trilha de cibersegurança](skills/cybersecurity-study-path/SKILL.md) | Monta um roteiro de estudos personalizado (Blue Team, Red Team ético, DevSecOps, Cloud) | "Quero começar em cibersegurança, qual trilha seguir?" |
| [Revisão DevSecOps](skills/devsecops-review/SKILL.md) | Revisa alterações de código, Dockerfiles, IaC e pipelines CI/CD antes da produção | "Essa alteração no meu Dockerfile é segura para produção?" |
| [Codificação segura](skills/secure-coding/SKILL.md) | Ensina a escrever código seguro (SQLi, XSS, hash de senhas, validação) com comparação Antes × Depois | "Como evito SQL Injection nessa consulta?" |
| [Análise de logs](skills/log-analysis/SKILL.md) | Ensina a interpretar logs (Nginx, SSH, firewall) e identificar anomalias em Blue Team | "O que significa essa sequência de erros no meu log?" |
| [Hardening de sistemas](skills/system-hardening/SKILL.md) | Orienta fortalecimento de Linux, SSH, containers e nuvem com menor privilégio | "Como deixo meu servidor Linux mais seguro?" |

### 🎓 Estudo, Carreira e Apoio (herdadas da base DIO Agent)

| Skill | Para que serve | Experimente pedir |
|-------|----------------|-------------------|
| [Plano de estudos](skills/study-plan/SKILL.md) | Organiza o que estudar, em que ordem e em quanto tempo | "Quero concluir este Bootcamp em 2 meses, me ajuda?" |
| [Destravar desafio](skills/unblock-challenge/SKILL.md) | Conduz você até a solução de um desafio com dicas graduais, sem entregar a resposta pronta | "Travei nesse desafio, me ajuda?" |
| [Explicar conceito](skills/explain-concept/SKILL.md) | Explica conceitos técnicos de forma simples, com analogias e exemplos | "Não entendi o que é uma API." |
| [Pesquisa na web](skills/web-search/SKILL.md) | Responde dúvidas atuais (versões, CVEs recentes, lançamentos) com fontes citadas | "Qual a versão estável do Node hoje?" |
| [Revisão de portfólio](skills/portfolio-review/SKILL.md) | Dá feedback sobre o seu portfólio e GitHub antes de buscar vagas | "O que falta no meu GitHub para uma vaga júnior?" |
| [Caminho AI Builder](skills/ai-builder-path/SKILL.md) | Ajuda a escolher o próximo passo na Carreira AI Builder | "Qual Formação AI Builder combina comigo?" |

---

## 📝 Modelos de prompt para começar

**🛡️ Análise de vulnerabilidades**
```
Quero analisar uma possível vulnerabilidade ou risco de segurança.
- Sistema/tecnologia: [ex: API Node.js, servidor Linux, banco PostgreSQL]
- Ambiente: [estudo/laboratório ou produção]
- Comportamento ou configuração observada: [descreva o problema, CVE ou configuração]
```

**⚙️ Revisão DevSecOps (pré-produção)**
```
Quero fazer uma revisão de segurança antes de subir esta alteração para produção.
- O que mudou: [cole o trecho de código, Dockerfile, IaC ou pipeline CI/CD]
- Onde vai rodar: [API pública, serviço interno, build]
```

**💻 Codificação segura**
```
Quero deixar este código mais seguro.
- Linguagem/framework: [ex: Python/Flask, Node/Express, Java/Spring]
- Código: [cole o trecho]
- Dúvida principal: [ex: evitar SQL Injection, salvar senhas, validar upload]
```

**📜 Análise de logs (Blue Team)**
```
Me ajuda a interpretar este trecho de log para identificar possíveis anomalias.
- Serviço: [ex: Nginx, SSH/auth.log, aplicação]
- Log: [cole as linhas relevantes, sem dados sensíveis]
```

**🔒 Hardening de sistemas**
```
Quero fortalecer a segurança do meu ambiente.
- Ambiente: [ex: VPS Linux Ubuntu, container Docker, conta AWS]
- Serviços que precisam ficar abertos: [ex: HTTPS 443 e SSH]
```

**🧪 Testes de segurança**
```
Quero aprender a testar a segurança do meu projeto de estudo.
- Tipo de sistema: [ex: API REST, aplicação web]
- Ambiente: [local ou laboratório autorizado]
- O que quero validar: [ex: autenticação, controle de acesso, headers HTTP]
```

**🗺️ Trilha de cibersegurança**
```
Quero montar uma trilha de estudos em cibersegurança.
- Meu nível atual: [iniciante, já sei redes/Linux, sou dev]
- Área de interesse: [Blue Team, Red Team, DevSecOps, Cloud Security, ainda não sei]
- Tempo disponível: [ex: 5 horas por semana]
```

---

## 📋 Exemplo de saída (Ficha de Análise de Risco)

Para permitir comparar casos diferentes com consistência, o SecMentor padroniza análises de risco neste formato:

```markdown
### 📋 Ficha de Análise de Risco
- **Cenário:** Banco PostgreSQL em servidor na nuvem com porta 5432 aberta para 0.0.0.0/0
- **Vulnerabilidade identificada:** Exposição Desnecessária de Serviço de Infraestrutura (CWE-284)
- **Princípio de segurança afetado:** Confidencialidade, Integridade e Disponibilidade
- **Impacto:** Crítico — risco de força bruta, exploração do serviço e exfiltração ou perda de dados.
- **Probabilidade:** Alta — varreduras automatizadas buscam portas padrão de banco constantemente.
- **Severidade:** Crítica
- **Justificativa da severidade:** Serviço crítico de armazenamento diretamente acessível na internet pública.
```

---

## 🗂️ Estrutura do repositório

```
secmentor/
├── README.md                            Guia do projeto
├── AGENTS.md                            Definição principal do agente (lida pelo harness)
├── CLAUDE.md                            Atalho para o Claude Code
├── agent/
│   ├── persona.md                       Identidade, tom e limites do SecMentor
│   └── knowledge/
│       ├── cybersecurity.md             Princípios, boas práticas e fontes de segurança
│       ├── dio-platform.md              Contexto da plataforma DIO
│       └── learning-experiences.md      Formatos educacionais da DIO
├── skills/                              Guias passo a passo por habilidade
│   ├── vulnerability-analysis/          Análise de vulnerabilidades + scenarios.md
│   ├── security-testing/                Metodologia de testes de segurança
│   ├── cybersecurity-study-path/        Trilha personalizada de cibersegurança
│   ├── devsecops-review/                Revisão de segurança pré-produção
│   ├── secure-coding/                   Boas práticas de codificação segura
│   ├── log-analysis/                    Análise de logs e detecção (Blue Team)
│   ├── system-hardening/                Hardening de Linux, containers e nuvem
│   ├── study-plan/                      Plano de estudos geral
│   ├── unblock-challenge/               Apoio gradual em desafios
│   ├── explain-concept/                 Explicação didática de conceitos
│   ├── web-search/                      Pesquisa na web com fontes
│   ├── portfolio-review/                Revisão de portfólio e GitHub
│   └── ai-builder-path/                 Orientação na Carreira AI Builder
└── docs/
    ├── glossary.md                      Glossário de termos
    └── youcom-mcp.md                    Como conectar busca externa via You.com
```

---

## 🙏 Base e Créditos

Este projeto foi construído a partir da arquitetura aberta do **[DIO Agent](https://github.com/digitalinnovationone/dio-agent)**, criado pela [DIO](https://dio.me), e personalizado com foco em **Cibersegurança**.

Se quiser criar novas skills para expandir o SecMentor, consulte [`skills/README.md`](skills/README.md).
