---
title: "レッスン 8 - 機能 PR を作成してマージする"
description: "フィルター機能、instruction、スキルの更新、QA プロファイル、テストをまとめてレビューし、PR を作成して Agent Merge を使います。"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

フィルター機能の実装、instruction の更新、スキルの更新、品質保証 (QA) プロファイル、テストを1つのブランチに保存しました。これらをまとめてレビューし、プルリクエストを作成します。星評価のプルリクエスト (PR) は自分でマージしましたが、今回は **Agent Merge** に手順を任せます。

> [!NOTE]
> 通常は、機能、instruction の更新、スキルの更新、QA エージェントを複数の PR に分けます。ワークショップを簡潔にするため、フィルター機能と品質確認の一連の作業を1つのセッションとブランチにまとめ、この PR に含めました。

このレッスンでは、次のことを行います。

- Agent Merge と、マージまでの手順を自動化する仕組みを確認します。
- 機能の PR 全体と検証結果を調べます。
- レビュー後にのみ Agent Merge を許可し、PR がマージされたことを確認します。

## シナリオ

フィルター機能の開発では、Copilot を使って計画、実装、検証を行いました。Tailspin Toys では、マージの許可は開発者が管理しながら、PR に関する残りの作業を自動化したいと考えています。

## Agent Merge とは

**Agent Merge** は、GitHub Copilot app でプルリクエストをマージ可能にするために必要な残りの作業を自動化します。有効にすると、アプリのセッションはプルリクエストを読み込み、CI チェックの失敗を修正し、レビューコメントに対応して、必要に応じて rebase します。その後、GitHub で許可され次第マージします。バックグラウンドで実行され、アプリを再起動しても継続し、PR がマージされると自動的に停止します。

ここまでは、自分で **Merge pull request** を選択してきました。Agent Merge に任せることもできますが、コードの編集やマージには、引き続き明示的な許可が必要です。マージ権限を与える前に、許可される操作と作業内容をレビューしてください。

## Agent Merge で PR を管理する

コードの作成とレビューが終わったら、Agent Merge に PR の残りの手順を管理させます。

1. エージェントピッカーで **Default agent** を選択します。
2. **Create PR** の横にあるドロップダウンを選択します。
3. **Agent Merge** を選択します。ボタンが **Agent Merge** に変わります。
4. **Agent Merge** ボタンを選択してプロセスを開始します。ドロップダウンのオプションを選ぶだけでは開始されません。

Agent Merge のプロセスが始まり、次の処理を行います。

- タイトルと説明を含むプルリクエストを作成します。
- Issue からセッションを開始した場合は、説明本文で関連する Issue を参照します。
- rebase を行い、またはターゲットブランチとのマージ競合に対処します。
- CI を監視し、すべてのチェックが成功することを確認します。
- 他の開発者や Copilot code review からのフィードバックを監視し、コメントを解決するために更新します。
- 任意で、すべてのチェックが成功したら PR を自動的にマージします。

すべてのチェックが成功したら、Agent Merge に PR のマージも任せます。

5. マージを許可する前に、PR の差分と検証結果をレビューします。
6. **Agent Merge** の横にあるドロップダウンを選択します。
7. **Merge pull request** の横にチェックが付いていることを確認します。
8. 次のようにエージェントに明示して、マージを依頼します。

    ```plaintext
    Merge the PR once all required checks and approvals pass. Do not bypass repository protections.
    ```

9. 進捗を確認し、報告された阻害要因を解決します。続行前に、PR の状態が **Merged** になっていることを確認します。マージ権限を有効にしたことやエージェントが実行中であることだけでは、マージ完了の確認になりません。

> [!IMPORTANT]
> Agent Merge は、リポジトリの保護や権限不足を回避しません。続行前に、それらの阻害要因を解消してください。

## まとめと次のステップ

コード生成、テストと検証、プルリクエストの処理など、開発プロセスの一部を自動化しました。このレッスンでは、次のことを行いました。

- Agent Merge と、マージまでの手順を自動化する仕組みを確認しました。
- 機能の PR 全体と検証結果を調べました。
- レビュー後にのみ Agent Merge を許可し、PR がマージされたことを確認しました。

次は、エージェントと一緒に作業を確認、計画、視覚化するため、[既存のキャンバスを使い、トリアージキャンバスを作成します][next-lesson]。

## リソース

- [GitHub Copilot app で Issue とプルリクエストを管理する][managing-issues-prs]
- [GitHub Copilot app について][about-copilot-app]

[next-lesson]: ../9-canvases/
[managing-issues-prs]: https://docs.github.com/copilot/how-tos/github-copilot-app/managing-issues-and-pull-requests
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
