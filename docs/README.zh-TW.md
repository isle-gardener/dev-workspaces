# dev-workspaces

🌐 [English](../README.md) | **臺灣正體中文**

## 開發
1. 在 WSL 主機將 repo clone 到 `env-*/`。
2. VS Code 執行 **Dev Containers: Reopen in Container**（修改設定後改用 **Rebuild**）。
3. 停止環境（WSL）：`podman compose --profile <strict|ext|go> stop`

多組環境請逐一啟動。

## 驗證
以下指令在容器內執行，路徑為 `/workspace/<repo>`

Node：

    pnpm install --frozen-lockfile
    pnpm check && pnpm build && pnpm test

各 repo 可用的指令以其 `package.json` 為準。

Go：

    go build ./... && go test ./...
