---
title: "练习 4 - 监控和管理智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

在前几项练习中，你让 Copilot 云端智能体执行了三个独立任务，用于改进用户体验和添加功能。云端智能体虽然可以异步、自主地工作，但仍然需要监控这些任务。

你可以使用多种工具管理分配给云端智能体的任务，包括 GitHub.com 上的[智能体页面][agents-page]。在这个任务控制中心中，可以查看所有带有未关闭拉取请求（PR）的智能体任务。你可以查看执行的操作，甚至在会话进行中引导智能体。

本课将学习如何：

- 使用智能体页面监控云端智能体任务。
- 在会话进行中引导智能体，要求它添加功能。

## 场景

将智能体分配为创建高对比度模式后，团队意识到同时添加浅色模式也很合适。既然正在更新网站样式并添加切换功能，就可以一起实现。现在引导智能体，确保它同时添加浅色和高对比度模式。

## 查看 Copilot 云端智能体任务

先查看分配给 Copilot 云端智能体的所有任务的当前状态。

1. 前往 [Copilot 智能体页面](https://github.com/copilot/agents)。
2. 查看主面板和左侧面板中的任务列表。你应该能看到分配给 Copilot 的任务，包括：
    - 更新代码文档。
    - 为修改游戏生成 API。
    - 为网站添加高对比度模式。
3. 选择一个正在运行的任务，查看 Copilot 已执行的操作，例如：
    - 从仓库检出代码。
    - 创建 Copilot 工作环境。
    - 设置 MCP 服务器。
    - 执行完成分配任务所需的各种步骤。

> [!NOTE]
> 列出的具体步骤会根据 Copilot 的工作状态和执行方式而变化。

4. 同时留意右侧出现的 PR 面板。你可以在这里查看 PR 和更改的文件，以便进一步监控。

## 引导云端智能体

现在已经了解当前正在执行的任务，可以要求 Copilot 在实现高对比度模式时一并添加浅色模式切换。

1. 选择正在添加高对比度模式的会话。具体标题会因 Copilot 采用的名称和当前工作状态而异。

    ![任务控制中心中的无障碍会话](../../../_images/ex6-accessibility-session.png)

2. 观察会话几分钟，直到它显示设置已完成并开始执行任务。出现类似下方的消息时，就说明进入了此阶段。
3. 在 **Steer active session while Copilot is working** 对话框中，添加以下提示：

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![Copilot 智能体页面中的任务界面，突出显示用于引导活动会话的对话框](../../../_images/ex6-steer-cloud-agent-task.png)

4. 按 <kbd>Enter</kbd> 发送提示。
5. 注意 Copilot 会确认收到提示，并将其纳入工作流程。

## 让 Copilot 继续工作

和之前一样，Copilot 会继续处理更新后的任务！完成发送提示时正在执行的步骤后，它会将新请求纳入工作流程。

和之前一样，这需要几分钟。此时可以暂停一下，回顾目前学到和探索的内容。

## 总结和后续步骤

本课介绍了 Copilot 智能体页面，它是监控和引导 GitHub Copilot 云端智能体任务的中心枢纽。你可以在此跟踪所有正在进行和已完成的任务、审查已完成的工作，甚至在任务执行过程中重新引导智能体，以调整范围或提供额外指导。

本课探索了以下内容：

- 使用任务控制中心和智能体页面监控云端智能体任务。
- 引导正在进行的会话，要求它添加功能。

Copilot 正在完成无障碍功能，接下来可以[迭代改进 Copilot 创建的拉取请求][next-lesson]。

## 资源

- [Copilot 智能体页面][agents-page]
- [关于自定义智能体][custom-agents]

---

| [← 上一课：自定义智能体][previous-lesson] | [下一课：迭代 Copilot 的工作 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
