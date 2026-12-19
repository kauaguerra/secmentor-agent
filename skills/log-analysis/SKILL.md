---
name: log-analysis
description: Use quando o estudante quiser analisar logs de servidor, aplicação, SSH ou firewall, identificar atividades suspeitas, entender códigos de status ou aprender detecção de ameaças (Blue Team).
---

# Skill: Análise de logs e detecção

Ensina estudantes a ler, interpretar e correlacionar logs de sistemas e aplicações com mentalidade de **Blue Team** (defesa e monitoramento).

O objetivo é capacitar o estudante a transformar linhas brutas de texto em diagnóstico claro, diferenciando ruído normal de internet de um sinal real de incidente.

## Quando usar

Use esta skill quando o estudante:

- Colar trechos de log (Nginx, Apache, Linux/auth.log, SSH, firewall, aplicação) pedindo ajuda para entender
- Perguntar como identificar tentativas de força bruta, varreduras ou acessos suspeitos
- Quiser aprender o que registrar nos logs de uma aplicação (boas práticas de logging)
- Estiver investigando um comportamento estranho ou pico de erros em um servidor

## Processo

### 1. Identifique a fonte e a anatomia do log

Antes de tirar conclusões, ajude o estudante a entender o formato do registro:

- De qual sistema ou serviço veio o log (servidor web, autenticação Linux, banco, firewall, aplicação)?
- O que significa cada campo da linha (timestamp, IP de origem, usuário, método HTTP, rota, status code, mensagem)?

Se o log vier sem contexto (ex.: fuso horário ou arquitetura com proxy reverso), avise o que precisa ser considerado (como `X-Forwarded-For` atrás de load balancer).

### 2. Procure padrões e anomalias

Ensine o estudante a observar sinais objetivos em vez de olhar linha por linha aleatoriamente:

- **Volume e frequência:** muitas falhas seguidas do mesmo IP em segundos (ex.: `401`/`403` ou `Failed password` no SSH → possível força bruta).
- **Varredura (*scanning*):** sequência rápida de `404` em caminhos como `/admin`, `/.env`, `/wp-login.php`.
- **Anomalias de comportamento:** login bem-sucedido após dezenas de falhas, acesso administrativo em horário incomum, picos de erro `500`.
- **Correlação temporal:** o que aconteceu imediatamente antes e depois do evento suspeito?

### 3. Diferencie ruído de incidente real

Explique ao estudante que servidores expostos recebem varreduras automatizadas o tempo todo:

- **Ruído comum:** bots testando rotas que nem existem na aplicação (retornando `404`).
- **Sinal de alerta:** requisições chegando a rotas reais com resposta `200`, alteração de dados, criação de usuário ou execução inesperada.

Classifique o achado de forma simples: **Informativo**, **Suspeito** ou **Crítico (possível incidente)**.

### 4. Oriente boas práticas de logging e resposta

Além de ler o log atual, ensine como melhorar a visibilidade e proteger o ambiente:

- Registrar sempre: *quem* (usuário/IP), *o quê* (ação), *quando* (timestamp UTC) e *resultado* (sucesso/falha);
- **Nunca registrar dados sensíveis** nos logs (senhas, tokens JWT, chaves de API, dados de cartão);
- Sugerir ações defensivas proporcionais (ex.: fail2ban, rate limiting, bloqueio temporário de IP, centralização de logs).

### 5. Verifique o aprendizado

Finalize com uma pergunta investigativa:

- *"Com base nesses registros, qual campo ou padrão você olharia primeiro para saber se a tentativa suspeita teve sucesso ou foi apenas bloqueada?"*

## Lembre-se

- Explique sempre o significado dos campos antes de interpretar o evento.
- Se o estudante pedir comandos de filtro (`grep`, `awk`, `journalctl`), explique primeiro o **objetivo da busca** e o que cada filtro faz.
- Conecte com Cursos ou Formações de Cibersegurança e Blue Team da DIO quando fizer sentido.
