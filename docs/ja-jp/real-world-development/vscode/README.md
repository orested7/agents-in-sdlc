---
slug: ja-jp/real-world-development/vscode
title: "Visual Studio Code"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

VS Code の **[GitHub Copilot Chat](https://code.visualstudio.com/docs/copilot/chat/copilot-chat)** から、普段使っているコードエディターで GitHub Copilot を利用できます。Visual Studio Code と GitHub Codespaces で Copilot Chat の agent mode を使い、MCP 経由で外部ツールに接続し、カスタムエージェントを利用します。IDE を離れずに、ファイル、ターミナル、問題を Copilot に参照させながら作業できます。

最初にカスタム instruction を追加して、Copilot がそれに従うことを確認します。次に agent mode を使い、UI、データレイヤー、テストにまたがるフィルター機能を構築します。続いて Playwright MCP サーバーを接続し、Copilot にブラウザーを操作させて機能をテストしてからプルリクエストを作成します。最後に、アクセシビリティ作業向けのカスタムエージェントを確認して使い、エディターを離れずに変更を監視、調整、反復します。

## 演習

| 演習 | トピック | 説明 |
|----------|-------|-------------|
| [0. 前提条件][ex0] | セットアップ | リポジトリと Codespace を作成します |
| [1. カスタム instruction][ex1] | コンテキスト | VS Code でカスタム instruction を追加して確認します |
| [2. Agent mode][ex2] | コード生成 | agent mode でフィルター機能を構築します |
| [3. Playwright MCP][ex3] | 外部ツール | Playwright MCP サーバーを使い、ブラウザーで機能をテストします |
| [4. カスタムエージェント][ex4] | 専門エージェント | カスタムエージェントを確認して使います |
| [5. エージェントの管理][ex5] | 監視 | エージェントセッションを監視して指示を追加します |
| [6. 反復改善][ex6] | レビュー | Copilot の作業をローカルでレビューし、次の手順を選びます |
| [オプション: Foundry を取り入れる][foundry-toolkit] | AI エージェント | VS Code と Foundry Toolkit でモデルを準備し、エージェントをデプロイしてサイトに接続します |

## 前提条件

参加前に、次のものを用意してください。

- [ ] 有効な **Copilot Student、Pro、Pro+、Business、Enterprise** のいずれかのプランがある GitHub アカウント
- [ ] GitHub Codespaces へのアクセス

> [!TIP]
> 有料プランを利用していない場合、認証済みの学生は [GitHub Education][student-plan] を通じて GitHub Copilot を無料で利用できます。**Copilot Student** プランには、このワークショップで使うエージェント、MCP、コードレビュー、Copilot CLI の機能が含まれているため、各ハーネスを完了できます。

[student-plan]: https://github.com/education/students

## はじめる

**[演習 0「前提条件」から始める →][ex0]**

[ex0]: 0-prerequisites/
[ex1]: 1-custom-instructions/
[ex2]: 2-agent-mode/
[ex3]: 3-mcp/
[ex4]: 4-custom-agents/
[ex5]: 5-managing-agents/
[ex6]: 6-iterating/
[foundry-toolkit]: 7-foundry-toolkit/
