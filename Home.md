# ZEN DYA Firmware 使い方ガイド

ZEN(分割キーボード)を、DYA(Runtime Input Processor Web UI)や ZMK Studio 経由で調整・設定するための使い方をまとめたページです。

## 1. このリポジトリをフォークして使う場合

このリポジトリ(MITライセンス)は、**フォークすれば他の方も自分のZENで使えます。** ビルドはZMK公式の再利用可能ワークフロー(`build-user-config.yml`)を使っており、追加のシークレット設定などは不要です。

1. このリポジトリ右上の **Fork** で自分のアカウントにフォークする
2. フォーク後、自分のリポジトリの **Actions** タブを開き、「I understand my workflows, go ahead and enable them」をクリックしてActionsを有効化する(GitHubの仕様で、フォーク直後はActionsが無効になっています)
3. 自分用にキー配置を変更したい場合は `config/keymap.keymap` を直接編集する(本リポジトリは本家 `zen-firmware` と違い、Keymap Editorアプリの設定は入っていないため、GitHub上でのファイル編集、またはローカルでのテキスト編集で行います)
4. 変更をコミット・pushすると自動でビルドが走ります(`Build ZEN DYA firmware`)。手動で走らせたい場合は `Actions` → `Build ZEN DYA firmware` → `Run workflow` でも可能です
5. あとは本ページの「2. ファームウェアの入手」以降と同じ手順で書き込みます

**フォーク時の注意点**

- 現在のキー配置・設定(`config/keymap.keymap`、`boards/shields/zen/zen_right.conf` など)は作者(hrimfaxi-genius)自身の構成がベースになっています。マクロコンボ機能やStudioロック設定などはそのまま使えますが、キー配置自体はご自身のキーボード構成に合わせて調整してください。
- DYAのWeb UI(`web/` ディレクトリ)を自分のGitHub Pagesで公開したい場合は、フォーク先リポジトリの `Settings > Pages` で `Source` を `GitHub Actions` に設定し、`Actions` から `Test and Build Web UI` を手動実行してください。公開しなくても、`web` ディレクトリをローカルで `npm run dev` すれば使えます。
- BLE管理機能(後述)は本リポジトリでもまだ未対応のため、フォークしても使えません。

## 2. ファームウェアの入手

1. [Actions タブ](../actions/workflows/build.yml) を開き、`main` ブランチの最新の **Build ZEN DYA firmware** の実行結果を開く(通常は push すると自動でビルドされます)
2. ページ下部の **Artifacts** から `firmware` zip をダウンロードして展開する
3. 展開したフォルダの中に、以下のUF2ファイルが入っています

| ファイル名 | 用途 |
| --- | --- |
| `zen_right_trackball_pmw3610_central.uf2` | 右手側(central)。通常運用で使う |
| `zen_left_peripheral.uf2` | 左手側(peripheral)。通常運用で使う |
| `settings_reset.uf2` | 初期化用(後述の「うまく接続できないとき」で使用) |

## 3. 通常の書き込み手順

1. 右手をUSB接続し、リセットボタン2度押し(またはブートローダーモード)でドライブとして認識させる
2. `zen_right_trackball_pmw3610_central.uf2` をドライブにコピーする
3. 左手も同様に `zen_left_peripheral.uf2` を書き込む
4. 両方とも再起動後、PC側のBluetooth設定からZENとしてペアリングする

## 4. DYA Studio(Web UI)への接続方法 — 重要

このファームウェアは ZMK Studio の **ロック機能を有効化**しています
(`CONFIG_ZMK_STUDIO_LOCKING=y`)。そのため、**DYAで「Connect Bluetooth」を押す前に、必ず以下の操作が必要**です。

> 1. キーボードでレイヤー3に入る
> 2. レイヤー3の1番目のキー(`&studio_unlock`)を押してStudioのロックを解除する
> 3. その状態でDYAの「Connect Bluetooth」を押す

この操作を忘れると、Windows側との通常のBluetoothペアリングはできていても、**DYAの端末一覧にZENが表示されません**(ロック中はStudio用のBLE広告が行われないため)。

接続後、しばらく操作しないと自動的に再ロックされます(デフォルトでは無操作 600秒でロック)。再度DYAに繋ぎ直すときも、毎回この unlock 操作が必要です。

## 5. うまく接続できない・ペアリングが不安定なとき

以下の手順で「全消去(all clear)」による初期化を行ってください。ポイントは、**左右どちらも片方ずつ初期化すること**です(片方だけ初期化すると、初期化していない側の古いボンディング情報が残り、接続不良の原因になります)。

1. Windowsの設定からZENのペアリングを削除する
2. `settings_reset.uf2` を書き込む(右手・左手、片方ずつ実施)
3. USBケーブルを外し、電源を入れ直す
4. 通常ファームウェア(`zen_right_trackball_pmw3610_central.uf2` / `zen_left_peripheral.uf2`)を書き込み直す
5. Windowsの設定からZENを再度ペアリングする
6. DYAに接続する場合は、上記「4. DYA Studioへの接続方法」の unlock 操作を忘れずに行う

## 6. DYAでできること

Web UI(接続方法は本リポジトリの `web/README.md` も参照)経由で、右手をUSBまたはBluetooth接続すると以下が設定できます。

- **pointer**: 右手ポインター(速度・回転・反転・自動レイヤー)
- **scroll**: 右手スクロール(速度・回転・反転・軸スナップ)
- **leftptr**: 左手ポインター
- **leftscr**: 左手スクロール
- **マクロコンボ**: キー位置を組み合わせたコンボをWeb UIから追加・編集(実機確認済み)

設定を変更したら、Web UIの「Storage」で `Persist to flash` を選ぶとフラッシュに保存され、再起動しても保持されます。「Save All」「Discard All」「Reset All」で全処理をまとめて操作できます。

## 7. 現時点で未対応の機能

- **BLE管理(zmk-module-ble-management)**: DYA Studioの「BLE管理」機能は未実装です。必要なZMKのブランチが現在使用中のものと異なる系統のため、対応するには別途検証が必要です(進行中の場合は `docs/design/` のドキュメントを参照してください)。

## 8. 開発に関する情報

Claude(設計)とCodex(実装)の分担ルールは `AGENTS.md` を、個別の設計判断の経緯は `docs/design/*.md` を参照してください。
