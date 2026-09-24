# VS Code 插件 OIDC Trusted Publishing 迁移指南

> **状态说明（截至 2026-09）：** Marketplace 管理页的 Trusted Publishing 配置 UI 尚未全面开放，`vsce publish --oidc` 的 CLI 端已就绪但无法完成策略绑定。本文档供 **从 PAT 迁移到 OIDC** 时使用，待 Microsoft 正式宣布 GA 后按此执行。

---

## 背景：为什么要迁移

| 认证方式 | 特点 | 状态 |
|----------|------|------|
| **PAT** | 长期 token，存 GitHub Secret | 2026-12-01 全局 PAT 退役 |
| **OIDC（原生）** | 无长期 secret，GitHub Actions 直接换短期凭证 | CLI 已支持，Marketplace UI 待开放 |
| **Azure Entra** | 无 PAT，需 Azure 订阅 | 当前官方推荐替代方案 |

若你之前用 `VSCE_PAT` 发布过 VSIX，迁移到 OIDC 后 **不再需要** `VSCE_PAT` Secret。

---

## 迁移前 Checklist

- [ ] 已在 [Marketplace](https://marketplace.visualstudio.com/manage) 创建 Publisher
- [ ] `package.json` 中 `publisher` 与 Publisher ID 一致
- [ ] 已有可工作的 PAT 发布流程（作为回退）
- [ ] 确认 Marketplace 已出现 **Trusted publishing → GitHub Actions** 入口（GA 信号）
- [ ] 使用 `@vscode/vsce` 较新版本（支持 `--oidc`，建议 ≥ 3.9.x）

---

## 第一步：Marketplace 侧配置 Trusted Publishing Policy

> ⚠️ 此步骤在 UI 开放前无法完成。以下字段来自 `@vscode/vsce` README 及社区已验证配置（如 [concurrent-c](https://github.com/sreekotay/concurrent-c)）。

1. 打开 [https://marketplace.visualstudio.com/manage](https://marketplace.visualstudio.com/manage)
2. 选择你的 Publisher
3. 找到 **Trusted publishing → GitHub Actions**（入口可能在 Publisher 的 `…` 菜单或设置中）
4. 新增一条策略，填写：

| 字段 | 说明 | 你的值（示例） |
|------|------|----------------|
| Organization or user | GitHub 用户名或组织名 | `my-org` |
| Repository | 仓库名（不含 owner） | `my-vscode-ext` |
| Workflow filename | 仅文件名，不含 `.github/workflows/` | `publish-vscode-extension.yml` |
| Environment name | 可选；若填写，workflow 必须声明同名 environment | `vscode-marketplace` |

**注意：**

- Workflow 文件名必须带 `.yml` 或 `.yaml`，大小写完全一致
- Marketplace 填了 Environment → GitHub workflow 必须写同名 `environment:`
- Marketplace 未填 Environment → workflow 也不要加 `environment:`
- **不需要** 再创建 PAT

---

## 第二步：GitHub 仓库配置

### 2.1 创建 Environment（若 Marketplace 策略填了 Environment）

1. 仓库 **Settings → Environments → New environment**
2. 名称与 Marketplace 策略中的 **Environment name** 完全一致（如 `vscode-marketplace`）
3. 可选：开启 **Required reviewers**（发布前人工审批）
4. 可选：限制仅 `main` 分支或 `v*` tag 可部署

### 2.2 移除 PAT Secret（迁移完成后）

迁移验证成功后，可删除：

- Secret 名称：`VSCE_PAT`（或你自定义的 `VSCODE_PAT` 等）

**迁移期间建议保留 PAT Secret**，OIDC 失败时可快速回退。

### 2.3 无需新增 Secret

OIDC 方式 **不需要** 任何 Marketplace token Secret。

---

## 第三步：Workflow 配置

项目内已提供模板：`.github/workflows/publish-vscode-extension.yml`

关键配置：

```yaml
permissions:
  contents: read
  id-token: write   # OIDC 必需

# 若 Marketplace 填了 Environment：
environment:
  name: vscode-marketplace

# 发布命令
run: npx @vscode/vsce publish --oidc
```

**认证互斥：** 不能同时使用 `--oidc`、`--pat`、`--azure-credential`。

---

## 第四步：package.json 要求

```json
{
  "name": "my-extension",
  "publisher": "your-publisher-id",
  "version": "1.0.0",
  "engines": { "vscode": "^1.85.0" },
  "repository": {
    "type": "git",
    "url": "https://github.com/my-org/my-vscode-ext.git"
  }
}
```

- `publisher` 必须与 Marketplace Publisher ID 完全一致
- 建议 `repository.url` 与 GitHub 仓库一致

---

## 第五步：迁移执行步骤

### 5.1 并行验证（推荐）

1. 保留现有 PAT workflow 不变
2. 新增 OIDC workflow 或增加 `workflow_dispatch` 手动触发 OIDC 发布 job
3. Marketplace UI 开放后，先配置 Trusted Publishing Policy
4. 手动触发 OIDC job，确认发布成功
5. 删除 PAT 相关 Secret 与 workflow 步骤

### 5.2 切换触发方式

```bash
# 与 PAT 时代相同：打 tag 触发
git tag v1.0.0
git push origin v1.0.0

# 或手动触发
gh workflow run publish-vscode-extension.yml
```

### 5.3 验证发布成功

- [Marketplace 插件页](https://marketplace.visualstudio.com/) 出现新版本
- CI 日志中 `vsce publish --oidc` 无 token exchange 错误
- 本地安装验证：`code --install-extension <publisher>.<name>`

---

## 从 PAT 迁移的对照表

| PAT 时代 | OIDC 时代 |
|----------|-----------|
| Azure DevOps 创建 PAT | 无需 PAT |
| GitHub Secret `VSCE_PAT` | 无需 Secret |
| `vsce publish` + `env.VSCE_PAT` | `vsce publish --oidc` |
| `permissions: contents: read` | 额外需要 `id-token: write` |
| 无 Environment 要求 | 若 Policy 填了 Environment，workflow 必须匹配 |

---

## 常见错误与排查

| 错误信息 | 可能原因 | 处理 |
|----------|----------|------|
| `GitHub Actions did not provide an OIDC token...` | 缺少 `id-token: write` | 在 publish job 加上该权限 |
| `No supported OIDC provider was detected` | 非 GitHub-hosted runner | 使用 `ubuntu-latest` 等官方 runner |
| `Marketplace OIDC token exchange failed` (403) | Trusted Publishing 策略未配置或不匹配 | 核对 org/repo/workflow/environment |
| `The '--oidc' and '--pat' options cannot be used together` | 同时设置了 OIDC 和 PAT | 去掉 `VSCE_PAT` 环境变量 |
| Marketplace 管理页找不到 Trusted publishing | UI 尚未 GA | 等待官方公告，暂用 PAT 或 Azure Entra |

---

## 回退方案

若 OIDC 发布失败，临时回退到 PAT：

```yaml
- name: 回退：使用 PAT 发布
  run: npx @vscode/vsce publish
  env:
    VSCE_PAT: ${{ secrets.VSCE_PAT }}
```

---

## 参考链接

- [@vscode/vsce Trusted publishing](https://github.com/microsoft/vscode-vsce#trusted-publishing)
- [vsce OIDC 实现 PR #1291](https://github.com/microsoft/vscode-vsce/pull/1291)
- [Marketplace Trusted Publishing 功能请求 #1422](https://github.com/microsoft/vsmarketplace/issues/1422)
- [Replace Marketplace Tokens with OIDC #1326](https://github.com/microsoft/vsmarketplace/issues/1326)
- [VS Code 发布文档](https://code.visualstudio.com/api/working-with-extensions/publishing-extension)
- [社区配置示例：concurrent-c](https://github.com/sreekotay/concurrent-c/blob/main/.github/workflows/publish-vscode-syntax.yml)

---

## 关注 GA 公告

建议在以下 issue 点击 **Subscribe**，收到 Microsoft 官方回复时第一时间迁移：

- https://github.com/microsoft/vsmarketplace/issues/1326
- https://github.com/microsoft/vscode-vsce/issues/1275

---

## OIDC Workflow 案例

```yml
# VS Code 插件发布 Workflow（OIDC Trusted Publishing）
#
# 【当前状态】Marketplace Trusted Publishing UI 尚未全面开放，本 workflow 暂无法直接使用。
# 待 Marketplace 管理页出现 "Trusted publishing → GitHub Actions" 并完成策略配置后启用。
#
# 【一次性 Marketplace 配置】（UI 开放后执行）
# 1. 打开 https://marketplace.visualstudio.com/manage
# 2. 选择 Publisher → Trusted publishing → GitHub Actions
# 3. 填写：Organization/user、Repository、Workflow filename、Environment name（可选）
# 4. 在 GitHub 创建同名 Environment（若 Marketplace 填了 Environment name）

name: 发布 VS Code 插件

on:
  # 推送 v* 标签时触发，例如 v1.0.0
  push:
    tags:
      - 'v*'
  # 允许在 Actions 页手动触发，便于迁移验证
  workflow_dispatch:

# 限制同一发布流程并发，避免重复上架
concurrency:
  group: publish-vscode-extension
  cancel-in-progress: false

# workflow 默认权限（publish job 会单独声明 id-token）
permissions:
  contents: read

jobs:
  # 测试 job：发布前先跑测试（可按项目裁剪）
  test:
    name: 测试
    runs-on: ubuntu-latest
    steps:
      - name: 检出代码
        uses: actions/checkout@v4

      - name: 安装 Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '22'   # @vscode/vsce 要求 Node >= 22
          cache: npm

      - name: 安装依赖
        run: npm ci

      - name: 编译（若有 TypeScript）
        run: npm run compile --if-present

      # Linux CI 跑 VS Code 集成测试需要虚拟显示
      - name: 运行测试（Linux）
        if: runner.os == 'Linux'
        run: xvfb-run -a npm test --if-present

      - name: 运行测试（非 Linux）
        if: runner.os != 'Linux'
        run: npm test --if-present

  publish:
    name: 发布到 VS Code Marketplace
    needs: test
    runs-on: ubuntu-latest
    timeout-minutes: 15

    # 若 Marketplace Trusted Publishing Policy 填了 Environment name，此处必须同名
    # 若 Marketplace 未填 Environment，删除整个 environment 块
    environment:
      name: vscode-marketplace
      url: https://marketplace.visualstudio.com/items?itemName=YOUR_PUBLISHER.YOUR_EXTENSION

    permissions:
      contents: read
      id-token: write   # OIDC 必需：允许 GitHub 签发 OIDC Token

    steps:
      - name: 检出代码
        uses: actions/checkout@v4

      - name: 安装 Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '22'
          cache: npm

      - name: 安装依赖
        run: npm ci

      - name: 编译（若有 TypeScript）
        run: npm run compile --if-present

      # 从 tag 解析版本号（去掉 v 前缀，例如 v1.0.0 → 1.0.0）
      - name: 解析发布版本
        id: version
        run: echo "version=${GITHUB_REF#refs/tags/v}" >> $GITHUB_OUTPUT

      # 【OIDC 发布】无需 VSCE_PAT Secret
      - name: 发布到 VS Code Marketplace（OIDC）
        run: npx --yes @vscode/vsce publish ${{ steps.version.outputs.version }} --oidc --no-update-package-json

      # 可选：打包 VSIX 并上传到 GitHub Release
      - name: 打包 VSIX
        run: npx --yes @vscode/vsce package --out extension.vsix

      - name: 上传 VSIX 到 GitHub Release
        uses: softprops/action-gh-release@v2
        with:
          files: extension.vsix
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}

  # 【回退 job】OIDC 未就绪或发布失败时，取消注释并配置 VSCE_PAT Secret 后使用
  # publish-with-pat:
  #   name: 发布到 VS Code Marketplace（PAT 回退）
  #   needs: test
  #   if: false   # 迁移完成后保持 false；需要回退时改为 true 并禁用 publish job
  #   runs-on: ubuntu-latest
  #   steps:
  #     - uses: actions/checkout@v4
  #     - uses: actions/setup-node@v4
  #       with:
  #         node-version: '22'
  #         cache: npm
  #     - run: npm ci
  #     - run: npm run compile --if-present
  #     - name: 解析发布版本
  #       id: version
  #       run: echo "version=${GITHUB_REF#refs/tags/v}" >> $GITHUB_OUTPUT
  #     - name: 发布（PAT）
  #       run: npx --yes @vscode/vsce publish ${{ steps.version.outputs.version }}
  #       env:
  #         VSCE_PAT: ${{ secrets.VSCE_PAT }}
```