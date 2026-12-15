# Gasho.Legacy

Gasho がモノレポだった間（2026-11-11〜2026-12-09）の記録です。**このリポジトリはアーカイブしてあり、今は使いません。** Issue・PR・コミット・タグは、記録としてそのまま残しています。

もとは `4rtofl/Gasho` という名前でした。`4rtofl/Gasho` の名前は、Gasho の公式サイトとドキュメントのリポジトリに使います。

## 今の Gasho

Gasho は、リポジトリを分けて開発しています。変更は [4rtofl/Gasho.Epic](https://github.com/4rtofl/Gasho.Epic) の Issue から始め、そこから各リポジトリに分けて進めます。

| リポジトリ | 中身 |
|---|---|
| [4rtofl/Gasho.Epic](https://github.com/4rtofl/Gasho.Epic) | 全体の Issue・リリースの系列・貢献の決まり。下のリポジトリを submodule に持つ |
| [4rtofl/Gasho.Daemon](https://github.com/4rtofl/Gasho.Daemon) | gasho-daemon（Rust）。各 working server でセッションを起動・操作する |
| [4rtofl/Gasho.Hub](https://github.com/4rtofl/Gasho.Hub) | gasho-hub（Gasho サーバー）と protocol |
| [4rtofl/Gasho.Web](https://github.com/4rtofl/Gasho.Web) | 画面（gasho-web）・plugin-sdk・E2E |
| [4rtofl/Gasho.Mobile](https://github.com/4rtofl/Gasho.Mobile) | iOS・Android のアプリ |
| [4rtofl/Gasho.GPUI](https://github.com/4rtofl/Gasho.GPUI) | GPUI のネイティブアプリ |
| [4rtofl/Gasho.Plugins](https://github.com/4rtofl/Gasho.Plugins) | プラグイン |

入れ方と使い方は、各リポジトリの README にあります。

## ここに残っているもの

| ディレクトリ | 中身 |
|---|---|
| `apps/daemon` | TypeScript 版の gasho-daemon。公開はやめた（#398）。今は [4rtofl/Gasho.Daemon](https://github.com/4rtofl/Gasho.Daemon) の Rust 版を使う。`apps/hub`・E2E の harness・docs が参照しているので、消さずに残している |
| `apps/hub` | TypeScript 版の gasho-hub。今は [4rtofl/Gasho.Hub](https://github.com/4rtofl/Gasho.Hub) を使う |
| `apps/web` | 画面。今は [4rtofl/Gasho.Web](https://github.com/4rtofl/Gasho.Web) を使う |
| `packages/protocol`・`packages/plugin-sdk` | 共有の型とプラグインの SDK。今は Gasho.Hub・Gasho.Web から公開している |
| `e2e` | Playwright の E2E テスト |
| `infra/release-trigger` | 定期実行の Cloudflare Worker。ソースは [4rtofl/Gasho.Epic の `infra/release-trigger`](https://github.com/4rtofl/Gasho.Epic/tree/main/infra/release-trigger) に移した。ここのものは直さない |
| `docs/` | モノレポだった頃のドキュメント。新しい `4rtofl/Gasho` に、同じファイル名で書き直して置く |
| `nakamaba/` | Nakamaba で配信している「🙏 Gasho」のサイト。新しい `4rtofl/Gasho` に移す |

置き場所は #339 で、アーカイブの手順は #343 で決めました。ブランチ（作業ブランチと、Issue・PR に貼った画像の置き場所の `assets/*`）も、消さずに残しています。

## フォント・アイコン・音

画面のフォントは [Gen Interface JP](https://gen.typesetting.jp/)（Inter と Noto Sans JP を組み合わせた書体）で、npm の `gen-interface-jp` を使い、Gasho サーバーから配信する。外部の CDN には取りに行かない。使う太さは Regular・Medium・SemiBold の3つで、どれも文字の範囲ごとに分かれたファイルなので、ブラウザーは表示する文字を含むファイルだけを読み込む。ライセンスは SIL Open Font License 1.1 で、全文を `apps/web/public/licenses/gen-interface-jp-OFL.txt` に置き、画面と一緒に `/licenses/gen-interface-jp-OFL.txt` で配信している。

ホーム画面のアイコン（`apps/web/public/icons/`）は、[Noto Emoji](https://github.com/googlefonts/noto-emoji) の 🙏（`2D/svg/emoji_u1f64f.svg`）を PNG にしたもの。Android が使う `icon-192.png`・`icon-512.png` は背景を透過にしてあり、Android はこれを白い丸の上に載せる。iPhone が使う `apple-touch-icon.png` は、画面の背景の色の上に置いてある（iPhone は透過した部分を黒で塗る）。ライセンスは SIL Open Font License 1.1 で、全文を `apps/web/public/licenses/noto-emoji-OFL.txt` に置き、`/licenses/noto-emoji-OFL.txt` で配信している。

拍手の音（`apps/web/src/assets/clap.mp3`。サイドバーのロゴの隠し機能で鳴らす）は、Freesound にある Landau00 の [HandClap1.wav](https://freesound.org/people/Landau00/sounds/463687/) のプレビュー（MP3）をそのまま使っている。ライセンスは CC0 1.0（パブリックドメイン）。頭の無音を飛ばすことと、音量をそろえることは、鳴らすときに画面（`apps/web/src/lib/clap.ts`）で行う。
