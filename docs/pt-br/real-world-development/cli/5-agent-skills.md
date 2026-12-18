---
title: "Lição 5 - Personalize e use um skill de verificações de qualidade"
description: "Explore o skill existente quality-checks, personalize o formato do relatório e use-o para validar a filtragem."
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

Escrever código envolve mais do que apenas escrever código. Já validamos manualmente o funcionamento do código e usamos arquivos de instruções para garantir que ele siga nossos padrões. Mas e os testes? E o lint? E as outras partes da integração contínua (CI)?

Para esses tipos de tarefas, os **agent skills** são a melhor opção. Os skills ajudam o Copilot a entender como executar operações como essas.

Nesta lição, você vai:

- explorar o skill `quality-checks` existente;
- personalizar o formato dos resultados;
- recarregar e executar o skill.

## Cenário

A Tailspin Toys usa o skill `quality-checks` para testes unitários, lint e verificações de tipos. A equipe quer melhorar o relatório para facilitar a leitura dos resultados.

## Instruções, scripts e recursos

Os agent skills agrupam instruções de tarefas reutilizáveis, scripts executáveis e recursos de apoio que um agente carrega quando necessário. Em sua forma básica, um skill é uma pasta com o nome do skill e um arquivo Markdown chamado `SKILL.md`. O Markdown contém metadados com nome e descrição para definir o skill, uma visão geral da função dele e orientações sobre quando deve ser chamado. A pasta também pode incluir subpastas com scripts e outros recursos a serem usados pelo skill.

> [!NOTE]
> Pastas e arquivos adicionais não são obrigatórios. O skill `quality-checks` da Tailspin Toys contém apenas `SKILL.md` porque usa os comandos existentes do projeto.

Os skills podem ficar na pasta `.github/skills` do projeto para serem compartilhados e reutilizados pela equipe ou na pasta de skills do usuário, `~/.copilot/skills`.

## Explore o skill

Vamos explorar o skill `quality-checks` criado pela equipe da Tailspin Toys para executar testes unitários, lint e verificações de tipos.

1. Volte ao Codespace. No editor do Codespaces, abra `.github/skills/quality-checks/SKILL.md`.
2. Leia `name` e `description` no início do arquivo. A descrição ajuda o Copilot a entender quando deve chamar o skill.
3. Leia as instruções e observe como elas orientam o Copilot no processo de testes e lint.
4. Observe que o skill ainda não inclui uma seção **Results output formatting**.

## Execute o skill antes de fazer uma alteração

Os skills podem ser chamados diretamente pelo Copilot CLI ou usando linguagem natural. Vamos pedir ao Copilot que execute as três verificações do skill.

1. Volte à conversa de filtragem no modo Interactive.
2. Use este prompt:

   ```plaintext
   Run the quality-checks skill for unit tests, lint, and type checks.
   ```

3. Observe o relatório final.

## Personalize o relatório

Queremos um relatório melhor, que informe o que foi executado, se houve sucesso e quais resultados as ferramentas apresentaram. Vamos atualizar o skill para gerar esse relatório.

1. Volte para `.github/skills/quality-checks/SKILL.md`.
2. Adicione a seção a seguir ao final do arquivo:

   ```markdown
   ## Results output formatting

   Upon completion, report each command that ran and whether it passed, failed, or was blocked. Include test counts, durations, errors, warnings, and other metrics only when the tool reports them. Identify the next action for any failure or blocker, and never describe a skipped or incomplete check as passed.
   ```

3. O arquivo será salvo automaticamente.

## Execute o skill atualizado

Agora vamos ver a alteração em ação. O Copilot CLI pode recarregar os skills editados sem reiniciar a conversa.

1. Digite:

   ```plaintext
   /skills reload
   ```

2. Use exatamente o mesmo prompt de antes:

   ```plaintext
   Run the quality-checks skill for unit tests, lint, and type checks.
   ```

3. Observe o relatório final e compare-o com o primeiro.

## Resumo e próximas etapas

Você personalizou e usou um agent skill existente. Nesta lição, você:

- explorou o skill `quality-checks` para testes unitários, lint e verificações de tipos;
- personalizou o formato dos resultados;
- recarregou e executou o skill.

Essa alteração acompanhará a filtragem no PR da funcionalidade. Em seguida, você permitirá que o Copilot interaja diretamente com o site [por meio do servidor MCP do Playwright][next-lesson].

## Mais exemplos de skills

Estes exemplos da comunidade servem como referência, não como tarefas adicionais:

- [Especificação de Agent Skills][skill-spec]
- [Fluxo de contribuição: `make-repo-contribution`][contribution-example]
- [Documentos de requisitos: `prd`][prd-example]
- [Diagramas e script de exportação incluído: `drawio`][drawio-example]
- [Testes de navegador: `webapp-testing`][browser-example]

[previous-lesson]: ../4-custom-instructions/
[next-lesson]: ../6-mcp-playwright/
[skill-spec]: https://agentskills.io/specification
[contribution-example]: https://github.com/github/awesome-copilot/tree/main/skills/make-repo-contribution
[prd-example]: https://github.com/github/awesome-copilot/tree/main/skills/prd
[drawio-example]: https://github.com/github/awesome-copilot/tree/main/skills/drawio
[browser-example]: https://github.com/github/awesome-copilot/tree/main/skills/webapp-testing
