# 固定 URL の Cloudflare Tunnel 接続仕様

- 公開接続先は `https://game-footsies-dojo.reisun.dev`。トンネルを再起動しても URL は変わらない。
- GitHub Pages 起動時に BASE_URL 下の `config.json` を `cache: no-store` で取得する。
- `apiBaseUrl` は完全な HTTPS URL。認証情報・クエリ・フラグメントを拒否する。
- 本番で欠落・不正な設定は画面にエラーを表示し、旧リバプロには接続しない。開発モードでは従来のローカル接続設定を使う。
- Pages ワークフローに固定 URL を既定値として管理する。`workflow_dispatch` の `api_base_url` は一時的な上書きに使える。旧 Repository Variable `QUICK_TUNNEL_URL` は参照しない。生成した `config.json` はコミットしない。
- API とトンネルの起動だけでは Pages を更新しない。URL が固定のため、起動時同期・常時監視・周期同期は不要。

## WebSocket

トンネルの接続先は `footsies-server:3001`。HTTP `/` がヘルスチェック。画面は `apiBaseUrl` の `https:` を `wss:` に変換する。リレーは `https://reisun.github.io`、localhost/127.0.0.1 のポート 5173、追加の `WS_ALLOWED_ORIGINS` を許可する。Origin がない非ブラウザクライアントも利用可能。ホスト側ポートは 127.0.0.1 のみで公開する。

## Dockerプロジェクト名・コンテナ名

- `game-footsies-dojo-websocket-relay-1`: オンライン対戦のWebSocket中継サーバー（HTTP `/` はヘルスチェック）。
- `game-footsies-dojo-quick-tunnel-1`: 中継サーバーを公開するcloudflared。

Compose プロジェクト名はベース Compose のトップレベル `name: game-footsies-dojo` で固定する。Docker Desktop の親階層は `game-footsies-dojo`、内部ネットワークは `game-footsies-dojo_default` となる。起動スクリプトからも同じ設定を使う。

両方ともcontainer_nameを指定し、Composeファイルの親ディレクトリ名に依存しない名前にする。Docker内の接続先service名は引き続き `footsies-server:3001`。

## プロジェクト名と起動

リポジトリと標準配置先は `reisun/game-footsies-dojo`、`~/workspace/game-footsies-dojo`。Pages の公開先は `https://reisun.github.io/game-footsies-dojo/`。画面上のゲームタイトルは変更しない。

```bash
python3 ~/workspace/web-publishing/scripts/named-tunnels.py start game-footsies-dojo
```

Docker 内のサービス名 `footsies-server` とポート `3001` は維持する。停止状態から名前を移行した場合、コンテナは停止したまま作成し、公開トンネルの起動は上記の起動コマンドで行う。

## 起動・停止と Pages の更新

プロジェクトのルートから実行する。

```bash
# API と固定トンネルを明示的に起動（Pages は更新しない）
python3 ../web-publishing/scripts/named-tunnels.py start game-footsies-dojo
# トンネルだけ停止（API・データ volume は維持）
python3 ../web-publishing/scripts/named-tunnels.py stop game-footsies-dojo
# 必要時のみ、公開ヘルス確認後に Pages の再デプロイを要求
python3 ../web-publishing/scripts/named-tunnels.py sync game-footsies-dojo
```

Pages は既定ブランチへの push でも固定 URL を使ってデプロイされる。再起動ごとの変数更新や GitHub 専用 PAT は不要。再デプロイ完了後に画面を再読み込みする。

共有設定は `../web-publishing/tunnels/game-footsies-dojo.yml`。互換性のため Compose サービス名 `quick-tunnel` を維持するが、実体は固定の named tunnel であり、Quick Tunnel の URL 発行要求は送らない。`restart: "no"` とし、停止・失敗後に自動起動しない。

トンネルコンテナへは当該トンネルの接続用トークンファイルだけを読み取り専用で渡す。Cloudflare 初期設定用 API トークンや GitHub 認証は渡さない。初期設定・認証更新・ログの確認方法は `../web-publishing/README.md` と `../web-publishing/docs/security-auth.md` を参照する。

この文書のファイル名は既存リンクとの互換性のため `quick-tunnel.md` を維持する。
