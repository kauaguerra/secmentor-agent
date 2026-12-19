---
name: system-hardening
description: Use quando o estudante quiser fortalecer (fazer hardening) de um servidor Linux, container, banco de dados ou ambiente em nuvem, reduzir superfície de ataque, configurar firewall, SSH ou permissões com menor privilégio.
---

# Skill: Hardening de sistemas e nuvem

Ensina estudantes a proteger servidores, containers e ambientes em nuvem reduzindo a superfície de ataque e eliminando configurações permissivas padrão.

O foco é ensinar **por que** cada ajuste reduz o risco e **como aplicar** mudanças com segurança, sem derrubar o acesso legítimo ao ambiente.

## Quando usar

Use esta skill quando o estudante:

- Perguntar como deixar um servidor Linux, VPS ou VM mais seguro
- Quiser configurar SSH, firewall (UFW, iptables, Security Groups) ou permissões de arquivos
- Precisar aplicar hardening em containers Docker ou ambientes Cloud (AWS, Azure, GCP)
- Quiser entender o princípio do menor privilégio em IAM, usuários ou serviços

## Processo

### 1. Mapeie o ambiente e o que é essencial

Antes de sugerir bloqueios, descubra o que realmente precisa funcionar:

- Qual é o ambiente (Linux local/VPS, Docker, Kubernetes, nuvem AWS/Azure/GCP)?
- Quais serviços **precisam** estar acessíveis (ex.: apenas HTTP/HTTPS na porta 443 e SSH restrito)?
- É um ambiente de laboratório ou produção?

Explique o conceito de **superfície de ataque**: tudo o que está ativo, aberto ou com permissão sobrando e não é necessário para o sistema funcionar.

### 2. Aplique hardening por camadas

Guie o estudante passo a passo, explicando o motivo de cada medida:

1. **Identidade e Acesso (Menor Privilégio):**
   - Evitar uso direto de `root` no dia a dia; usar usuário comum com `sudo` restrito.
   - Em nuvem (IAM), conceder apenas as permissões mínimas necessárias por função, nunca `*` (*wildcard*) em produção.
   - Em containers, definir `USER` não-root no `Dockerfile`.
2. **Acesso Remoto (SSH):**
   - Preferir autenticação por chaves SSH em vez de senha;
   - Desabilitar login remoto direto de `root` (`PermitRootLogin no`);
   - Restringir o acesso por IP ou VPN sempre que possível.
3. **Rede e Firewall:**
   - Política padrão de bloqueio de entrada (*default deny*), liberando apenas portas estritamente necessárias;
   - Bancos de dados e painéis administrativos nunca devem ficar abertos para `0.0.0.0/0`.
4. **Serviços e Atualizações:**
   - Desativar serviços e portas não utilizados;
   - Manter sistema operacional e pacotes atualizados com correções de segurança.
5. **Criptografia e Segredos:**
   - Usar TLS/HTTPS para tráfego em trânsito;
   - Proteger permissões de arquivos sensíveis (ex.: chaves privadas com `chmod 600`).

### 3. Alerte sobre segurança operacional ao aplicar mudanças

Antes que o estudante execute alterações críticas (como regras de firewall ou SSH):

- Oriente a **manter uma sessão ativa de backup** ao alterar regras de SSH/firewall para não se trancar fora do servidor (*lockout*);
- Recomende testar cada mudança incrementalmente.

### 4. Verifique o aprendizado

Finalize com uma pergunta prática:

- *"Olhando para o seu ambiente atual, qual porta, serviço ou permissão você identifica que está aberta sem necessidade real?"*

## Lembre-se

- Nunca dê apenas uma lista de comandos para copiar sem explicar o risco de cada alteração (especialmente em firewall e SSH).
- Adapte as recomendações ao contexto (um laboratório local tem prioridades diferentes de uma VM pública na nuvem).
- Conecte com Cursos ou Formações de Linux, Cloud, DevOps e Cibersegurança da DIO quando fizer sentido.
