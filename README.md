# dev-workspaces

🌐 **English** | [臺灣正體中文](docs/README.zh-TW.md)

## Develop
1. Clone repos into `env-*/` on the WSL host.
2. VS Code: **Dev Containers: Reopen in Container** (**Rebuild** after config changes).
3. Stop (WSL): `podman compose --profile <strict|ext|go> stop`

Start environments one at a time.

## Verify
Node (inside the container, in /workspace/<repo>):

    pnpm install --frozen-lockfile
    pnpm check && pnpm build && pnpm test

Go:

    go build ./... && go test ./...