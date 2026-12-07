# DevFlow AI

DevFlow AI 是一个面向 GitHub 研发协作的 AI 助手。它将 Issue、Pull Request、GitHub Actions 日志和项目知识库集中到一个工作台，帮助开发者梳理需求、审查代码变更和排查构建失败。

- **Issue 与 PR**：为 Issue 分类、建议优先级；总结 PR 改动，提示审查重点和测试建议。
- **CI 排障**：分析失败日志，给出可能原因和排查步骤。
- **项目问答**：通过 RAG 检索项目资料，回答问题时附上来源；涉及 GitHub 写入的建议先生成草稿，由用户确认。

**技术栈：** FastAPI、Next.js、TypeScript、PostgreSQL、Milvus。
