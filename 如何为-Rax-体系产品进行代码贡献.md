# Rax 体系代码贡献指南

Rax 从诞生的第一天起就拥抱开源，也希望更多的开发者可以给我们贡献代码。基于这个背景，我们希望可以通过这篇文档帮助开发者更好的给 Rax 体系产品贡献代码。

## Rax 体系包核心架构

<img src="https://img.alicdn.com/imgextra/i1/O1CN01jbESoD1JB0NlJm6jZ_!!6000000000989-2-tps-1014-673.png" />

Rax 体系主要分为三层：

- Rax Core：面向多端场景的渐进式轻量 React UI 库
  - 核心是[ Rax DSL](https://github.com/alibaba/rax/blob/master/packages/rax/README.md)，通过[ Driver ](https://github.com/alibaba/rax/tree/master/packages/driver-universal)抹平了各个容器的渲染能力；另外还通过[ JSX Plus ](https://github.com/jsx-plus)为 JSX 提供了指令的能力
- Rax App 研发框架：面向无线多端场景领先、稳定的研发框架
  - 工程构建能力：以[ build scripts ](https://github.com/ice-lab/build-scripts)作为工程构建的基础，分别通过 [`build-plugin-rax-web`](https://github.com/raxjs/rax-app/tree/master/packages/plugin-rax-web) /[ `build-plugin-rax-miniapp`](https://github.com/raxjs/rax-app/tree/master/packages/plugin-rax-miniapp) /[ `build-plugin-rax-kraken` ](https://github.com/raxjs/rax-app/tree/master/packages/plugin-rax-kraken)/[ `build-plugin-rax-weex`](https://github.com/raxjs/rax-app/tree/master/packages/plugin-rax-weex) 支持构建出可以运行在各个容器的产物
  - 运行时能力：提供了面向多端统一的运行时能力，比如生命周期、TabBar 方案等
  - 更多关于小程序相关的框架能力参见，[raxjs/miniapp](github.com/raxjs/miniapp)
- Rax 生态：
  - 组件元件：提供了可以运行在[多端的基础组件集合](github.com/raxjs/rax-components)
  - Uni API：提供了[小程序容器和 Web 容器的跨端 API 解决方案](https://github.com/raxjs/universal-api)

## 如何提一个 PR

更加详细的描述可以[参考这篇文档](https://github.com/alibaba/rax/blob/master/.github/CONTRIBUTING.md)，PR 过程**使用英文**。

### 分支名规范

- 新特性：`feat/` + 特性简述
- 修复问题：`hotfix/` + 问题简述
- 重构：`refactor/` + 重构内容
- 代码优化或其它修改：`chore/` + 修改内容
- 某个包发布：`release/包名-版本号`
- 统一发布：`release-next`

### Commit type 规范

- feat (新的特性)
- fix (修复已知问题)
- perf (性能优化)
- refactor (代码重构)
- test (补充测试用例)
- build (仓库自身构建相关变动)
- ci (仓库 CI 流程修改)
- chore (对功能表现没有任何影响的修改)
- revert (还原上一次的 commit)

### PR 描述

在提交 PR 前，尽可能详细的描述 PR 主要做了什么事情，以及介绍相关的背景。如果是功能性的修改，请提供示例 DEMO，方便其他人更容易看出来在做什么。

## Rax Core 代码贡献

### Clone 仓库

核心库仓库：`git clone https://github.com/alibaba/rax.git`

JSX Plus 仓库：https://github.com/jsx-plus

### 开发流程

- `npm run setup` 安装仓库依赖以及关联仓库中各个包
- `npm run watch` 监听仓库文件修改，对产物进行热更新
- `npm run test` 保证代码修改可以通过测试用例
- `npm run lint` 保证代码符合仓库的 lint 规则

**注意：** 在对仓库进行功能型修改时，必须要添加对应单元测试。

