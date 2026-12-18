---
title: "演習 1 - カスタム instruction (Cloud agent)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: Copilot cloud agent →][next-lesson]

生成 AI を使うときは、コンテキストが重要です。タスクを特定の方法で進める必要がある場合や、Copilot に知っておいてほしい背景情報がある場合は、必要な情報を参照できるようにします。[Instruction file][instruction-files] を使うと、何をしてほしいかだけでなく、どのように進めてほしいかも伝えられます。

この演習では、次のことを行います。

- リポジトリのカスタム instruction とパス単位の instruction file を通じて、プロジェクト固有のコンテキスト、コーディングガイドライン、ドキュメント標準が Copilot にどう渡るかを確認します。
- `.github/copilot-instructions.md` にリポジトリ全体に適用する標準を追加します。

> [!NOTE]
> VS Code や CLI のハーネスとは異なり、ここでは instruction の変更前後を比較するプロンプトを実行しません。Copilot cloud agent は GitHub Issue に対して非同期で動作するため、リアルタイムで影響を比較することは困難です。後続の演習で cloud agent が作成したプルリクエストをレビューするときに、この instruction file の影響を確認します。

## Instruction file

### シナリオ

Tailspin Toys には、開発プラクティスに関するガイドラインと要件があります。たとえば、次のとおりです。

- データレイヤーには、必ず単体テストを用意します。
- UI はダークモードで、現代的な印象にします。
- TSDoc の doc comment をコードに追加します。
- 各ファイルの先頭に、ファイルの役割を説明するコメントブロックを追加します。

Instruction file を使い、これらのプラクティスに沿ってタスクを実行するための情報を Copilot に渡します。

### カスタム instruction

カスタム instruction を使うと、コンテキストや設定を Copilot に渡し、コーディングスタイルや要件を理解させられます。コーディング規約、ライブラリ、含めたいコメントなどを指定して、より関連性の高い提案やコードを得ることができます。リポジトリ全体に適用する instruction と、特定のファイル種別に適用するタスクレベルの instruction を作成できます。

Instruction file には次の2種類があります。

- `.github/copilot-instructions.md` は、リポジトリに対する**すべて**のリクエストで Copilot に渡される単一の instruction file です。技術スタック、開発中のものの概要、ベストプラクティスなど、ほとんどのチャットや CLI のリクエストに関連するプロジェクトレベルの情報を記載します。
- `.github/instructions/*.instructions.md` は、特定のタスクやファイル種別向けの instruction file です。TypeScript や Astro などの言語、UI コンポーネントの作成、単体テストの追加といったタスクのガイドラインを記載できます。

> [!NOTE]
> IDE で作業する場合、instruction file は Copilot Chat のコード生成にのみ使われ、コード補完や next-edit suggestion には使われません。
>
> Copilot Chat、Copilot CLI、Copilot cloud agent は、コード生成時にリポジトリレベルの instruction と `applyTo` frontmatter を持つ `*.instructions.md` ファイルの両方を使います。
>
> Copilot は AGENTS.md や CLAUDE.md など、[ほかの標準を使った instruction file][custom-instructions-support]もサポートしています。

### Instruction file を管理するためのベストプラクティス

Instruction file の作成に関する詳しい説明は、このワークショップの範囲外です。サンプルプロジェクトの例は、一般的な方法を示しています。

- `copilot-instructions.md` には、作成中のものの説明、プロジェクト構造、全体に適用するコーディング標準など、プロジェクトレベルのガイダンスを記載します。
- `*.instructions.md` は、単体テスト、Astro コンポーネント、データレイヤーなどのファイル種別や、特定のタスク向けの詳細な instruction に使います。
- 自然な言葉で明確に説明し、コードのよい例と避けるべき例を示します。

Instruction file の作成にも AI の利用にも、唯一の方法はありません。試しながら、プロジェクトに合う方法を見つけてください。

> [!TIP]
> GitHub Copilot を使うプロジェクトには、幅広いタスクに対応する instruction file を用意すると便利です。このプロジェクトには、[UI 更新][ui-instructions]や [Astro][astro-instructions]など、さまざまな用途のファイルがあります。
>
> Copilot は instruction file の生成も支援できます。各環境での操作は異なります（例: VS Code の **Configure Chat → Generate Agent Instructions**、Copilot CLI の `/init`）。使用中の環境に関するレッスンで、適切な場面に案内があります。
>
> テンプレートや出発点を探す場合は、instruction file、カスタムエージェントなどのリソースを集めた [awesome-copilot][awesome-copilot]を確認してください。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## このプロジェクトのカスタム instruction file を確認する

このリポジトリに含まれる instruction file を確認します。中核となる `copilot-instructions.md` と、さまざまなタスクに対応する `*.instructions.md` ファイルがあります。エディターか GitHub Web UI で開いてください。

1. `.github/copilot-instructions.md` を開きます。
2. プロジェクトの簡潔な説明と、**Agent notes**、**Code standards**、**Scripts**、**Repository Structure** などのセクションを確認します。**Code standards** の **GitHub Actions Workflows** のガイダンスにも注目してください。これらの内容は、Copilot とのあらゆるやり取りに適用されます。
3. `.github/instructions` フォルダーを開いて確認します。Astro ファイル、Drizzle データレイヤー、テストなどの instruction があります。
4. `.github/instructions/unit-tests.instructions.md` を開き、先頭の `applyTo` フィールドを確認します。この glob は、どのファイルに instruction を適用するかを決めます。ここでは、たとえば `**/*.test.ts` に一致する TypeScript のテストファイルが対象です。
5. このプロジェクトの単体テスト作成に関する instruction を確認します。
6. `.github/instructions/drizzle.instructions.md` を開いて末尾までスクロールします。`unit-tests.instructions.md` などの別の instruction file や、プロジェクト内の既存ファイルへのリンクがあります。大きな instruction を小さく再利用しやすい単位に分け、Copilot に例を示せます。（記載されているパスはリポジトリルートではなく、instruction file からの相対パスです。）

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** セクションでは、プロジェクトのコーディング標準を説明していますが、コード内のドキュメント化はまだ必須ではありません。次の手順で TSDoc の doc comment とファイルコメントヘッダーのルールを追加します。

## リポジトリ全体に適用する標準を追加する

この演習で行う編集は、コード内に TSDoc の doc comment とファイルレベルのコメントヘッダーを追加するよう、プロジェクト全体のルールを追加することです。後の演習で Issue を割り当てると、cloud agent がこのルールを読み取ります。

まず、作業用のブランチを作成します。cloud agent は Issue の対象ブランチから instruction を読みますが、変更を整理して commit するためにもブランチを用意します。

1. Codespace のターミナルで、新しいブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions-cloud
   ```

前の説明のとおり、`.github/copilot-instructions.md` は Copilot にプロジェクトレベルの情報を提供します。コーディング標準に新しいルールを加えましょう。

1. `.github/copilot-instructions.md` をもう一度開きます。
2. 27行目付近にある **Code formatting requirements** セクションを探します。現在はコーディング標準が記載されていますが、コード内ドキュメントに関するルールがありません。
3. 既存の標準の直後に、次の Markdown を追加します。ファイルヘッダーと TSDoc の doc comment を Copilot に指示します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. `copilot-instructions.md` を保存します。

> [!TIP]
> 前のレッスンで学んだように、instruction file は、全体的なガイダンス向けのリポジトリレベル (`.github/copilot-instructions.md`) にも、特定の言語、ファイル種別、タスク向けの `*.instructions.md` にも作成できます。コードコメントのルールなど、プロジェクト全体の標準にはリポジトリレベルのファイルが適しています。

## Instruction の変更を commit、push、マージする

Cloud agent は、Issue の対象ブランチにある instruction file を読み込みます。次の演習で Copilot に Issue を割り当てるとき、Copilot は `main` からブランチを作成します。そのため、cloud agent が instruction を参照できるよう、変更を `main` に取り込みます。

1. ステージして commit します。

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. ブランチを push します。

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. github.com で `custom-instructions-cloud` から `main` へのプルリクエストを開き、マージします。次の演習で cloud agent が作業を開始するときに、この instruction を参照できます。

> [!TIP]
> このワークショップでは `main` に直接作業してもかまいません。その場合はブランチの作成を省略して、`main` に直接 commit します。ここでは実際のプロジェクトでの手順に近づけるため、ブランチを使っています。

## まとめと次のステップ

このプロジェクトの instruction file を調べ、Copilot がコンテキストを取得する仕組みを確認しました。また、`.github/copilot-instructions.md` にリポジトリ全体の標準を追加しました。残りのハーネスで cloud agent が作成するプルリクエストを確認し、この標準が適用される様子を見ます。

次は、Copilot cloud agent に[最初の Issue を割り当てます][next-lesson]。

## リソース

- [GitHub Copilot のカスタマイズに使う instruction file][instruction-files]
- [カスタム instruction 作成のベストプラクティス][instructions-best-practices]
- [Copilot 向けのよりよいカスタム instruction を作る5つのヒント][copilot-instructions-five-tips]
- [Awesome Copilot — instruction file などのリソース集][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
