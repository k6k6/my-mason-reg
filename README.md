# my-mason-reg

个人 [Mason](https://github.com/mason-org/mason.nvim) registry，用于补充官方 registry 未收录的软件。
基于官方 [GitHub registry 示例](https://github.com/mason-org/registry-examples/tree/main/github) 初始化。

## 目录结构

- `packages/<package-name>/package.yaml`：软件包定义，目前包含 [tsrs](./packages/tsrs/package.yaml)。
- `.github/workflows/release.yaml`：推送到 `main` 后，由官方 action 检查包定义变更并发布 registry。
- `.github/workflows/package-tests.yaml`：PR 校验和软件包安装测试，也支持手动运行。
- `renovate.json`：继承官方的包版本更新规则；安装 [Renovate GitHub App](https://github.com/apps/renovate) 后生效。
- `.editorconfig`：沿用官方 registry 的格式规范。

`packages/` 中只能放包定义，不放 `.gitkeep` 等占位文件。Git 不跟踪空目录，CI 会在校验前创建它。

## 本地接入

需要 Neovim >= 0.10、Mason 2.x。读取 YAML 包定义还需要
[Mike Farah 的 yq](https://github.com/mikefarah/yq)，可先从官方 registry 执行 `:MasonInstall yq`。

在现有 Mason 配置中加入本仓库，保留官方 registry：

```lua
require("mason").setup({
    registries = {
        "file:/home/kong/git-apps/my-mason-reg",
        "github:mason-org/mason-registry",
    },
})
```

自定义 registry 排在前面，同名包优先使用自定义定义；其他软件包仍从官方 registry 获取。
如仓库位置变化，请同步修改 `file:` 路径。

## GitHub 接入与发布

1. 将仓库推送到 GitHub，默认分支设为 `main`。
2. 添加包定义并推送到 `main`；Release workflow 会编译并上传 `registry.json.zip` 和 `checksums.txt`。
3. 首次 Release 成功后，将本地 `file:` 条目替换为 `github:<owner>/my-mason-reg`，保留官方条目。
4. 执行 `:MasonUpdate`，随后可用 `:MasonInstall <package-name>` 安装。

`<owner>` 替换为实际 GitHub 用户名或组织名；若远端仓库改名，也需同步修改。
GitHub 接入需要已发布的 registry release，仅推送 YAML 文件还不够。
若仓库尚无提交，先提交初始化文件，再单独提交包定义；官方 Release action 通过 HEAD 与父提交的差异判断是否发布。
Release job 已声明 `contents: write`；如组织策略限制此权限，需要先允许 workflow 创建 release。

## 添加软件包

新建 `packages/<package-name>/package.yaml`，目录名必须与定义中的 `name` 一致，文件以 `---` 开头。
至少填写 `name`、`description`、`homepage`、`licenses`、`languages`、`categories`、`source`；
`source.id` 使用带版本的 package URL（purl），并按需填写 `bin` 等安装信息。

参考官方 [包定义文档及示例](https://github.com/mason-org/mason-registry/blob/main/CONTRIBUTING.md#package-specification)
和 [JSON Schema](https://github.com/mason-org/registry-schema/releases/latest/download/package.schema.json)。
官方 registry 的收录门槛不适用于本仓库，但包定义仍须符合 Mason schema。

先通过本地 `file:` 配置验证安装，再提交 PR。手动触发 Package tests 时，`packages` 参数填写包定义路径，
例如 `packages/tsrs/package.yaml`；多个路径以空格分隔。官方测试套件会使用多个平台 runner，注意 Actions 配额。

## tsrs

[tsrs](https://github.com/oxc-project/tsrs) 是 Rust 实现的 TypeScript 7 编译器、language server 和 JavaScript API。
当前固定版本为 `7.1.0-rc.4`（RC，非稳定版），许可证为 Apache-2.0。

- 通过 npm 安装，需要 Node >= 16.20.0 和 npm；不要禁用 optional dependencies。
- npm 自动选择上游平台二进制，同时保留 TypeScript 标准库等配套资源，无需本地 Rust 编译。
- 支持 macOS x64/arm64、Linux x64/arm64（glibc/musl）和 Windows x64/arm64。
- 提供 `tsrs` 和 `tsrs-lint`；后者是 Oxlint 的 type-aware lint 后端，不是常规的独立 lint CLI。
- 包定义带有 `neovim.lspconfig: tsrs`，但安装软件不等于自动启用 LSP。

### 手动验证步骤（尚未执行）

以下示例适用于 Linux/macOS，需要已安装 Mason 2.x、Neovim >= 0.11，并能在终端找到 Mike Farah 的 `yq`。
Windows 需要改用相应临时目录及 `.cmd` 入口。其他平台的安装结果也需要在对应机器上单独验证。

1. 在本仓库根目录检查依赖，然后创建隔离配置。`TSRS_MASON_PLUGIN` 默认为 lazy.nvim 的插件目录，按实际位置修改。
   配置、软件安装和 Neovim 数据均位于临时目录，不修改现有 Neovim 配置。

   ```sh
   node --version
   npm --version
   yq --version

   export TSRS_REGISTRY="$PWD"
   export TSRS_MASON_PLUGIN="${XDG_DATA_HOME:-$HOME/.local/share}/nvim/lazy/mason.nvim"
   export TSRS_TEST_DIR="$(mktemp -d /tmp/tsrs-mason-test.XXXXXX)"
   cat > "$TSRS_TEST_DIR/init.lua" <<'LUA'
   vim.opt.rtp:prepend(assert(vim.env.TSRS_MASON_PLUGIN))
   require("mason").setup({
       install_root_dir = vim.env.TSRS_TEST_DIR .. "/mason",
       registries = {
           "file:" .. vim.env.TSRS_REGISTRY,
           "github:mason-org/mason-registry",
       },
   })
   vim.lsp.config("tsrs", {
       cmd = { "tsrs", "--lsp", "--stdio" },
       filetypes = { "typescript", "typescriptreact", "javascript", "javascriptreact" },
       root_markers = { "tsconfig.json", "jsconfig.json", "package.json", ".git" },
   })
   vim.lsp.enable("tsrs")
   LUA
   XDG_DATA_HOME="$TSRS_TEST_DIR/data" \
   XDG_STATE_HOME="$TSRS_TEST_DIR/state" \
   XDG_CACHE_HOME="$TSRS_TEST_DIR/cache" \
       nvim --clean -i NONE -u "$TSRS_TEST_DIR/init.lua"
   ```

2. 在临时 Neovim 中更新 registry 并安装指定版本，等待完成。

   ```vim
   :MasonUpdate
   :lua print(require("mason-registry").has_package("tsrs"))
   :MasonInstall tsrs@7.1.0-rc.4
   ```

   验收：`has_package` 为 `true`，Mason 显示安装成功。失败时查看 `:MasonLog`，不要只凭包出现在列表里判断成功。

3. 检查版本和两个 executable 的解析位置。

   ```vim
   :!npm ls --prefix $TSRS_TEST_DIR/mason/packages/tsrs tsrs --depth=0
   :!$TSRS_TEST_DIR/mason/bin/tsrs --version
   :lua print(vim.fn.exepath("tsrs"), vim.fn.exepath("tsrs-lint"))
   ```

   验收：安装的 npm 包版本为 `7.1.0-rc.4`，CLI 能正常输出版本；两个入口都解析到临时 Mason 的 `bin/`，
   不是已有的全局或项目安装。CLI 还可能显示它对应的 TypeScript 版本，不要将两者混淆。

4. 在启动 Neovim 的终端创建一个明确有类型错误的项目并运行编译器。

   ```sh
   mkdir -p "$TSRS_TEST_DIR/project"
   printf '%s\n' '{"compilerOptions":{"strict":true,"noEmit":true},"files":["index.ts"]}' \
       > "$TSRS_TEST_DIR/project/tsconfig.json"
   printf '%s\n' 'export const value: number = "wrong";' 'value;' \
       > "$TSRS_TEST_DIR/project/index.ts"
   "$TSRS_TEST_DIR/mason/bin/tsrs" --noEmit -p "$TSRS_TEST_DIR/project"
   ```

   验收：报告 TS2322，退出码非零。再将 `"wrong"` 改成 `1`，重跑同一命令，应无类型错误且退出码为零。
   在临时 Neovim 中执行 `:edit $TSRS_TEST_DIR/project/index.ts`、`:checkhealth vim.lsp`，确认仅有 `tsrs` 客户端附着。
   将文件改回错误版本并保存，确认收到 TS2322；光标移到 `value` 上按 `K`，确认 hover 返回类型信息。
   LSP 结果应与编译器一致，而不只是进程能够启动。

5. 退出临时 Neovim 后清理临时目录。

   ```sh
   rm -rf -- "$TSRS_TEST_DIR"
   unset TSRS_REGISTRY TSRS_MASON_PLUGIN TSRS_TEST_DIR
   ```

这些是待执行的验收步骤，不代表已通过安装、编译、LSP 或跨平台测试。
