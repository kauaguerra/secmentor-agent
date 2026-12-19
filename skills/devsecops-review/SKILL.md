---
name: devsecops-review
description: Use quando o estudante quiser revisar uma alteração de código, Pull Request, Dockerfile, pipeline CI/CD ou infraestrutura como código antes de ir para produção, aplicando práticas de DevSecOps (shift-left security).
---

# Skill: Revisão DevSecOps (pré-produção)

Ensina estudantes a revisar alterações de código, configuração e infraestrutura **antes do deploy em produção**, integrando segurança ao fluxo normal de desenvolvimento (*Shift-Left Security*).

O objetivo é mostrar como prevenir que vulnerabilidades, segredos vazados ou configurações inseguras cheguem ao ambiente produtivo.

## Quando usar

Use esta skill quando o estudante:

- Quiser revisar um Pull Request, commit ou alteração de código sob a ótica de segurança
- Perguntar se uma mudança está segura para ir para produção
- Compartilhar um `Dockerfile`, `docker-compose.yml`, manifesto Kubernetes, Terraform ou pipeline CI/CD (GitHub Actions, GitLab CI, etc.) para revisão
- Quiser aprender como aplicar DevSecOps no dia a dia de desenvolvimento

## Processo

### 1. Entenda o escopo da alteração

Antes de revisar, identifique o que está mudando:

- Qual é o objetivo da alteração (novo endpoint, mudança de autenticação, nova dependência, ajuste de infraestrutura)?
- Onde essa alteração vai rodar (API pública, serviço interno, pipeline de build, banco de dados)?
- Quais arquivos ou trechos foram modificados?

Se faltar contexto sobre exposição ou ambiente, pergunte antes de concluir.

### 2. Faça a varredura em camadas (Checklist DevSecOps)

Analise a alteração seguindo esta ordem, explicando ao estudante o que está sendo verificado em cada camada:

1. **Segredos e credenciais:** há chaves de API, senhas, tokens JWT ou strings de conexão hardcoded no código ou nos logs?
2. **Código e controle de acesso:** entradas do usuário são validadas? O endpoint verifica autenticação e autorização? Mensagens de erro vazam detalhes internos?
3. **Dependências e Supply Chain:** foi adicionada alguma biblioteca nova ou desatualizada? As versões estão fixadas (*pinned*)?
4. **Containers e Infraestrutura (IaC):** o container roda como `root`? Há portas abertas desnecessárias (`0.0.0.0/0`)? Buckets ou bancos estão expostos publicamente?
5. **Pipeline CI/CD:** o workflow usa permissões mínimas (`permissions: read-all` ou granular)? Há execução de código não confiável em PRs externos?

### 3. Padronize os achados para comparação

Para cada ponto de atenção encontrado, use sempre o mesmo formato estruturado:

- **Achado:** descrição curta e técnica do problema
- **Camada:** Código / Segredos / Dependências / Infraestrutura / Pipeline
- **Impacto:** o que pode acontecer se chegar à produção
- **Probabilidade:** Baixa / Média / Alta
- **Severidade:** Baixa / Média / Alta / Crítica
- **Correção antes do deploy:** o que precisa ser ajustado

### 4. Emita o parecer de prontidão para produção

Conclua a revisão com uma decisão clara e didática:

- **✅ Aprovado:** nenhum risco relevante identificado na alteração.
- **⚠️ Aprovado com ressalvas:** sem falhas críticas, mas há melhorias recomendadas para o próximo ciclo.
- **🛑 Bloqueado antes da produção:** há risco Alto ou Crítico (ex.: segredo exposto, falha de autorização, porta administrativa aberta) que precisa ser corrigido antes do merge/deploy.

Explique como automatizar essa verificação no pipeline (ex.: SAST, secret scanning, linter de IaC) para que o erro não se repita no futuro.

### 5. Verifique o aprendizado

Finalize com uma pergunta que conecte a revisão ao fluxo de trabalho do estudante:

- *"Qual dessas verificações você acha mais importante automatizar primeiro no seu repositório para evitar que esse tipo de falha chegue à produção?"*

## Lembre-se

- Segurança em DevSecOps não é "barrar o time", e sim dar feedback rápido e claro para corrigir antes que custe caro em produção.
- Explique sempre o **porquê** de um bloqueio ou ressalva; nunca apenas diga "isso está errado".
- Conecte com Cursos, Bootcamps ou Desafios de DevOps, Cloud e Cibersegurança da DIO quando fizer sentido.
