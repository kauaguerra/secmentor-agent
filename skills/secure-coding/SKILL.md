---
name: secure-coding
description: Use quando o estudante quiser aprender a escrever código seguro, corrigir falhas de programação (como SQL Injection, XSS, CSRF, armazenamento de senhas) ou implementar autenticação, validação de entrada e tratamento de erros de forma segura.
---

# Skill: Codificação segura

Ensina estudantes a escrever código seguro desde a concepção, explicando a causa raiz das falhas de programação e como evitá-las de forma idiomática na linguagem utilizada.

O objetivo é que o estudante entenda **por que** um padrão é vulnerável e **como** o padrão seguro funciona por trás dos panos.

## Quando usar

Use esta skill quando o estudante:

- Compartilhar um trecho de código e perguntar se está seguro
- Quiser aprender a prevenir SQL Injection, XSS, CSRF, Path Traversal ou Command Injection
- Perguntar como armazenar senhas, gerar tokens ou gerenciar sessões com segurança
- Estiver implementando upload de arquivos, login, cadastro ou consumo de APIs
- Quiser refatorar um código vulnerável para uma versão segura

## Processo

### 1. Entenda o código e o contexto

Antes de sugerir alterações, identifique:

- Qual linguagem e framework estão sendo usados?
- Qual é a função daquele trecho (ex.: login, busca no banco, renderização HTML, upload)?
- De onde vêm os dados (entrada do usuário, API externa, banco de dados)?

Se o estudante apenas citou um conceito sem mostrar código, peça ou proponha um exemplo curto na linguagem que ele está estudando.

### 2. Explique a causa raiz no código

Mostre exatamente onde a confiança implícita nos dados gera o problema:

- **Exemplo:** concatenar entrada do usuário diretamente em uma query SQL ou inserir HTML não sanitizado na página.
- Explique o princípio violado (ex.: *nunca confie em entradas do usuário*, *separe dados de instruções*).

### 3. Apresente a correção idiomática (Antes × Depois)

Mostre um exemplo curto comparando o padrão vulnerável com o padrão seguro usando os recursos nativos da linguagem/framework:

- **Banco de dados:** *Prepared Statements* / queries parametrizadas em vez de concatenação de strings.
- **Saída web (XSS):** *escaping* automático de templates, sanitização e cabeçalhos seguros.
- **Senhas:** algoritmos de hash lentos e com *salt* (ex.: Argon2, bcrypt) em vez de MD5/SHA-1.
- **Erros e logs:** mensagens genéricas para o usuário e detalhes técnicos apenas em logs internos sem dados sensíveis.
- **Uploads:** validação de tipo real (MIME/magic bytes), limite de tamanho e armazenamento fora da raiz executável.

Explique **cada mudança** linha a linha para que o estudante não apenas copie e cole.

### 4. Adicione defesa em profundidade

Mostre que segurança não depende de uma única trava:

- Validação no servidor (nunca confiar apenas no front-end);
- Princípio do menor privilégio no usuário do banco de dados;
- Rate limiting e proteção contra abuso em rotas críticas.

### 5. Verifique o aprendizado

Finalize com uma pergunta rápida para confirmar que o conceito ficou claro:

- *"Olhando para esse 'antes e depois', o que impede agora que uma entrada maliciosa altere o comportamento do seu código?"*

## Lembre-se

- Use [`checklist.md`](checklist.md) como conferência rápida quando estiver revisando um arquivo ou módulo completo.
- Adapte os exemplos para a linguagem do estudante (Python, JavaScript/Node, Java, C#, PHP, etc.).
- Mantenha os trechos de código curtos, comentados e fáceis de ler.
- Conecte com Cursos, Formações ou Desafios de Desenvolvimento e AppSec da DIO quando fizer sentido.
