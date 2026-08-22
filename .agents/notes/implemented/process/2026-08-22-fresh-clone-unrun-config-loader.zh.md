# Agent Note: Fresh-clone builds install tsdown's unrun peer and derive the repository root loader-safely

Status: implemented

[English](2026-08-22-fresh-clone-unrun-config-loader.md) | 中文

## 问题

在二进制文件不含编译期 TypeScript 支持的 Node 运行时上（`process.features.typescript === false`；Ubuntu 通过 apt 打包的 Node 22.x 是常见例子），新克隆的仓库执行 `pnpm run build` 会失败。tsdown 0.22.2 按自动规则选择配置文件加载器：运行时原生支持 TypeScript 时用 native 加载器，否则用 `unrun` 包。tsdown 只把 `unrun` 声明为可选 peerDependency（`"unrun": "*"`），pnpm 不会自动安装可选 peer，而仓库根的 devDependencies 列出了 tsdown 其余的可选 peer（`tsx`、`publint`）却漏了 `unrun`——于是首次构建在第一个配置文件处即报 `Failed to import module "unrun". Please ensure it is installed.` 并终止。缺失 peer 这一半已由上游 [discussion #623](https://github.com/deepseek-ai/deepseek-harness/discussions/623) 独立报告过。

安装 `unrun` 之后暴露出 `packages/client/tsdown.client.ts` 的第二个缺陷。该预设以 `fileURLToPath(new URL('../..', import.meta.url))` 推导仓库根。在 native 加载器下，这一推导能从 `packages/client/tsdown.client.ts` 到达根目录。而在 unrun 加载器下，打包后的预设收到的替换模块 URL 带有末尾分隔符（`…/packages/client/tsdown.client.ts/`），对带末尾分隔符的路径做 `'../..'` 会少爬一层——落在 `…/packages/`。于是清单扫描 `packages/*/*/package.json` 一无所获，第一个查询自身生产依赖的包（`@deepseek-ai/dsh-api-remotes`）报错 `no packages/*/*/package.json declares the name @deepseek-ai/dsh-api-remotes`，尽管其清单文件真实存在。

## 决策

两处修改，都只涉及构建工具：

1. 根 devDependencies 在 tsdown 其余可选 peer 旁安装 `unrun`。默认加载器选择所依赖的可选 peer，就是本仓库的直接依赖，而不是听天由命的环境假设。
2. `packages/client/tsdown.client.ts` 中的 `REPOSITORY_ROOT` 改为从 `process.cwd()` 向上逐级查找含有 `pnpm-workspace.yaml` 的目录来定位，找不到时抛出错误并写明查找规则。两种调用形式解析结果一致：workspace 构建评估每个包配置时的工作目录就是仓库根；单包构建（`pnpm --filter <pkg> bundle`）起始于包目录，向上查找同样到达同一个根。

## 备选方案

- **要求具备原生 TypeScript 支持的 Node 构建，彻底去掉 `unrun`。** 否决：engines 范围允许任意 `^22.19 || >=24` 二进制，发行版打包合法地不内置 TypeScript 编译支持，构建必须在声明的整个版本范围内可用，而不能只为某一种运行时形态服务。
- **在构建脚本中强制 `--config-loader tsx`。** 否决：在 tsx 4 下配置加载以 `SyntaxError: Unexpected identifier 'as'` 失败，当前不可行；把脚本钉死在单一加载器上也限制了 tsdown 未来的演化空间。
- **保留 URL 推导，并在清单扫描为空时回退。** 否决：一个值两条推导路径会在不同加载器间静默分叉；用 workspace 标记定位根目录在两种加载器下都正确，是消除歧义，而不是事后修补。
- **在上游 unrun/tsdown 修复 URL 替换行为。** 暂缓：打包加载器有权定义自己的 `import.meta.url` 替换语义；依赖某个具体替换形态会让本仓库的构建耦合到另一个项目的实现细节。末尾分隔符行为仍应上报上游。

## 后果

- 新克隆的仓库在声明引擎范围内的每个 Node 版本上均可构建，包括不带编译期 TypeScript 支持的二进制。
- 仓库根被操作性定义为「工作目录之上最近的含 `pnpm-workspace.yaml` 的目录」；需要该根目录的代码应复用 `findRepositoryRoot()`，而不要从模块 URL 重新推导——模块 URL 在配置加载器打包后不再具有稳定语义。
- CI 跑在原生支持 TypeScript 的 Node 上，端到端不会经过 unrun 路径，因此本修复针对该配置的验证来自本地复现（[复现记录](https://github.com/deepseek-ai/deepseek-harness/discussions/623)）；未来若增加非原生 Node 的 CI 任务，即可将其永久固定下来。
