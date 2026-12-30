# Karaage Android Game

ブラウザ上のAndroid環境でAPKを試すための非公式ランチャーです。実際のAndroid実行環境は [wasmdroid](https://wasmdroid.dev/) を利用します。

## 公開URL

https://karaage-chikin.github.io/android-game/

## Prototype v0.4.0

- ブラウザ機能チェック：WebGL2、JSPI APIの存在、端末種別、取得可能な場合の端末メモリ情報
- チェック結果をOK/注意として表示（実際の起動成功や空きメモリを保証するものではありません）
- wasmdroidを別タブで開く外部リンク
- APKの選択・自動転送・サーバー保管は行わず、wasmdroid側でファイルを選択する手順を案内
- 7種類の症状に対応するエラーコード付き診断
- 起動前チェックリスト、手順カード、FAQ、安全上の注意
- ダーク/ライト表示切替、簡易英語表示切替、横画面・狭い画面対応
- キーボードフォーカス、スキップリンク、ライブリージョン、動きを減らす設定への配慮
- canonical、description、OGP基本情報、Twitter Card、GitHub Issuesへの導線

## 利用手順

1. 対応ブラウザで公開ページを開き、対応状況を確認します。
2. 「wasmdroidを別タブで開く」を押します。
3. wasmdroid上でAndroid環境を選び、Startを押します。
4. Androidが起動したら、wasmdroidのAPK-InstallからAPK等を選択します。
5. インストール後、アプリ一覧からゲームを起動します。

## 重要な制限

- 本サイトはランチャー・案内ページです。APKを選択してwasmdroidへ自動転送する機能はありません。
- iPhone/iPadでのwasmdroid実行は未対応です。iPadOS版ChromeもWebKitベースのため、この制限を回避できません。
- wasmdroidの対応ブラウザ、JSPI/WebGL2要件、メモリ目安、対応CPUアーキテクチャ、対応ファイル形式は変更される可能性があります。最新情報は [wasmdroid公式README](https://github.com/Aditya1404Sal/wasmdroid) を確認してください。
- 本ページの機能チェックはブラウザAPI等の簡易検査です。空きメモリ、GPU性能、通信品質、wasmdroidの起動成功、個々のゲームの互換性は判定・保証できません。
- エラー診断は選択式の一般的な切り分け案内です。wasmdroid内部のログや外部サイトのエラーを自動取得しません。
- Android実行画面内部の画面回転はwasmdroidとアプリ側の対応に依存します。
- Save my phoneの保存先・保存期間・復元方法はwasmdroid側の仕様です。本サイトでは管理しません。

## セキュリティ・プライバシー

本ランチャーはAPKファイルを読み込んだり、アップロード・保存したりしません。APKの選択と実行は外部サービスwasmdroid上で行います。出所不明のAPKにはマルウェア等のリスクがあり、ブラウザ内の仮想環境であっても安全を保証できません。自作アプリまたは権利者が正規に配布するファイルのみを利用してください。

本サイトは非公式の実験的プロジェクトであり、互換性、データ保持、サービス継続、データ消失について保証しません。外部サービスを利用する際は、そのサービスの利用条件とプライバシー説明を確認してください。

## 既知の未実装・今後の課題

- APKをランチャーからwasmdroidへ直接引き渡す連携
- wasmdroid内部ログの自動取得（外部オリジン制約があるため現状未対応）
- 実機・個別ゲームの互換性データベース
- iPadOSで動作する別のAndroid実行方式
- PWA/オフライン実行。大容量のAndroid環境を本サイトがホストするものではありません。

## 報告

不具合は [GitHub Issues](https://github.com/karaage-chikin/karaage-chikin.github.io/issues) に報告してください。端末名、OS、ブラウザ、症状、表示されたエラーコードがあると調査に役立ちます。パスワード、認証トークン、個人情報は投稿しないでください。

## License

このランチャーのコードはMIT Licenseです。wasmdroid、Androidおよび関連コンポーネントは各プロジェクト・権利者のライセンスと条件に従います。