# Karaage Android Game

スマートフォン向けのブラウザAndroid実行ランチャー（試験版）。

## 公開URL
https://karaage-chikin.github.io/android-game/

## 現在の仕様
- APKファイル選択（このページから外部送信しない）
- 選択したAPKのファイル名・サイズ表示
- wasmdroidを別タブで開く
- Android側でAPKを再選択してインストールする案内

## 重要な制限
この試験版はAPKをwasmdroidへ自動転送しません。別オリジンのWebサイトへローカルファイルを自動で渡すことはできないため、Android実行環境側で同じAPKを選び直す必要があります。

wasmdroidはAndroidスマートフォンではChromeが対象です。WebAssembly/JSPI/WebGL2、十分なメモリが必要で、ARM64アプリのみ対応します。すべてのゲームが動作するわけではありません。

## 次の開発段階
1. 実機Chromeでwasmdroidの起動・メモリ使用量を検証
2. セッション保存と復元のUI
3. 対応APK形式・ABIの事前チェック
4. 自前ホスティング可否と無料枠を検証

## License
このランチャーのコードはMIT License。wasmdroid、Android/LineageOS、関連コンポーネントは各プロジェクトのライセンスに従います。
