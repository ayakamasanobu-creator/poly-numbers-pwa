多面体ナンバーズ — 3D TIME ATTACK (PWA版)

【同梱ファイル】
- index.html                ゲーム本体（Three.js r128 内蔵・PWA対応済み）
- manifest.webmanifest      PWAマニフェスト（アプリ名・アイコン・表示設定）
- sw.js                     オフライン対応Service Worker
- icons/icon-192.png        ホーム画面用アイコン（192x192）
- icons/icon-512.png        スプラッシュ/ストア用アイコン（512x512）
- icons/icon-maskable-512.png  Androidマスク対応アイコン（512x512）
- icons/apple-touch-icon.png   iOSホーム画面用アイコン（180x180）
- icons/icon.svg            ベクターファビコン

【公開・インストール方法】
Service Worker は HTTPS 環境または localhost でのみ動作します（file:// では無効）。
以下のいずれかの方法で配信してください。

1. 静的ホスティングへそのままアップロード
   GitHub Pages / Netlify / Cloudflare Pages / Vercel などに
   このフォルダの中身一式を同じ階層構造のまま配置します。

2. ローカルで確認する場合
   このフォルダで以下を実行し、ブラウザで http://localhost:8000 を開きます。
   python3 -m http.server 8000

3. 端末へのインストール
   - Android (Chrome): メニュー「ホーム画面に追加」または「アプリをインストール」
   - iPhone / iPad (Safari): 共有ボタン →「ホーム画面に追加」

【更新時の注意】
index.html などを更新した場合は、sw.js 先頭の CACHE_NAME
（例: 'poly-numbers-pwa-v1' → 'poly-numbers-pwa-v2'）を変更すると、
利用者のキャッシュが自動的に新しくなります。
