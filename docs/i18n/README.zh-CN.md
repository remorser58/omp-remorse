# omp-remorse / omp-ulw — 概览与入门

[English](https://github.com/remorser58/omp-remorse/blob/main/docs/i18n/README.en.md) · [日本語](https://github.com/remorser58/omp-remorse/blob/main/docs/i18n/README.ja.md) · [한국어](https://github.com/remorser58/omp-remorse/blob/main/docs/i18n/README.ko.md) · [简体中文](https://github.com/remorser58/omp-remorse/blob/main/docs/i18n/README.zh-CN.md)

omp-remorse 收录 omp-ulw 扩展，为 OMP 提供模型专用提示及按会话启用的规划、执行、研究和审查工作流。

这是此分支的简要指南，并非原 README 的完整翻译。

本仓库是以下项目的公开分支: [dbc-hbin/omp-superkit](https://github.com/dbc-hbin/omp-superkit).

## 主要功能

- 在会话中启用 ULW，并按需要选择专门的工作流命令。
- 将模型提示预设与 Markdown 工作流模板分开管理。
- 将 OMO 工作流适配到 OMP 时保留项目指令和既有权限边界。

## 开始使用

先安装 OMP 并克隆本仓库，再用扩展参数加载 index.ts。在克隆后的仓库目录中使用下面的命令。主 README 列出了可用的斜杠命令。

```sh
omp -e ./index.ts
```

## 运行条件与范围

这是面向现有 OMP 环境的扩展，不是独立模型服务。兼容性取决于宿主扩展 API。来源和各资源的许可证记录在 upstream/ 与相应技能目录中。

## 常见问题

### /ulw 会自动启动所有专业工作流吗？

不会。README 明确说明普通 /ulw 不会自动启用专业工作流，需要选择对应命令。

### 模型提示存放在哪里？

运行时预设在 upstream/presets.js，OMP 适配在 presets.ts。prompts/ 存放的是工作流调用模板。

## 原始文档

- [README.md](https://github.com/remorser58/omp-remorse/blob/main/README.md)
- [index.ts](https://github.com/remorser58/omp-remorse/blob/main/index.ts)
- [presets.ts](https://github.com/remorser58/omp-remorse/blob/main/presets.ts)
- [upstream/presets.js](https://github.com/remorser58/omp-remorse/blob/main/upstream/presets.js)
- [upstream](https://github.com/remorser58/omp-remorse/tree/main/upstream)

参考源码版本: [45cd8398d5ac](https://github.com/remorser58/omp-remorse/commit/45cd8398d5acfd644f6e2920671b157c39627296).
