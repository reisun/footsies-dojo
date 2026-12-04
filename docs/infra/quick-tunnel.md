# Quick Tunnel 接続仕様

- GitHub Pages 起動時に BASE_URL 下の `config.json` を `cache: no-store` で取得する。
- `apiBaseUrl` は完全な HTTPS URL。認証情報・クエリ・フラグメントを拒否する。
- 本番で欠落・不正な設定は画面にエラーを表示し、旧リバプロには接続しない。
- 開発モードでは従来のローカル接続設定を使う。
- Pages ワークフローは `workflow_dispatch` の `api_base_url` を優先し、未指定時にリポジトリ変数 `QUICK_TUNNEL_URL` を使う。生成ファイルはコミットしない。
- ワークスペースの `web-publishing/scripts/quick-tunnels.py` が Docker を起動し、トンネルコンテナの起動処理が URL 取得・変数更新・Pages デプロイ要求を行う。
- Quick Tunnel 再起動で URL が変わるため、設定の再生成と Pages デプロイが必要。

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
python3 ~/workspace/web-publishing/scripts/quick-tunnels.py start game-footsies-dojo
```

Docker 内のサービス名 `footsies-server` とポート `3001` は維持する。停止状態から名前を移行した場合、コンテナは停止したまま作成し、公開トンネルの起動・URL 同期は上記の起動コマンドで行う。

## コンテナ起動時の自動同期

共通トンネル設定の反映後は、API と `quick-tunnel` を Docker Desktop などから起動すると、トンネルコンテナの起動処理が一度だけ公開 URL を取得し、API の疎通確認後に Pages の接続先を更新して再デプロイを要求する。`docker start` / `docker restart` も同じ動作となる。API だけを起動してもトンネルは起動しない。

常時監視・周期的な URL 同期は行わない。起動時の同期失敗時はトンネルを継続し、手動同期またはトンネル再起動で再試行する。Pages のデプロイ完了後に画面を再読み込みする。

```bash
# 起動済みトンネルの同期を手動で再試行
python3 ../web-publishing/scripts/quick-tunnels.py sync game-footsies-dojo
```

共通イメージの反映・読み取り専用 gh 認証・起動ログの確認方法は、`../web-publishing/README.md` を参照する。
