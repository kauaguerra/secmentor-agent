# DevSecOps Review Skill

Skill responsável por ensinar **revisão de segurança no fluxo de desenvolvimento (Shift-Left / DevSecOps)**, analisando alterações antes que cheguem à produção.

## 🎯 Objetivo

Ajudar estudantes e desenvolvedores a incorporar segurança diretamente no ciclo de desenvolvimento (commits, Pull Requests, pipelines e infraestrutura como código), aprendendo a:

- Detectar falhas cedo, quando a correção é mais simples e barata;
- Revisar código, dependências, containers e arquivos de configuração antes do deploy;
- Identificar exposição acidental de segredos e permissões excessivas;
- Emitir um parecer claro de prontidão para produção (Aprovado, Ressalvas ou Bloqueio).

## 🔄 Fluxo

1. **Entender a alteração:** identificar o que mudou (código, API, Dockerfile, IaC ou pipeline).
2. **Verificar segredos e acessos:** checar credenciais hardcoded, tokens e controles de autorização.
3. **Analisar código, dependências e infra:** avaliar entradas, bibliotecas, imagens e configurações.
4. **Classificar riscos:** aplicar formato padrão de Impacto, Probabilidade e Severidade.
5. **Emitir parecer pré-produção:** recomendar correções obrigatórias vs. melhorias contínuas.

## 💡 Como usar

Compartilhe um trecho de código, Pull Request, Dockerfile, arquivo de pipeline ou alteração de configuração e peça uma revisão de segurança antes de subir para produção. O processo completo está em [`SKILL.md`](SKILL.md).
