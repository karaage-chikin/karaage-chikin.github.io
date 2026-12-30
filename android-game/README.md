# Karaage Android Game

Androidスマートフォン・PC・iPadから同じページを開けるブラウザAndroidランチャー（試験版）。ただし、端末ごとに実行対応状況は異なります。

## 公開URL
https://karaage-chikin.github.io/android-game/

## 現在の仕様
- APKファイル選択（このページから外部送信しない）
- 選択したAPKのファイル名・サイズ表示
- 端末判定と対応状況の表示
- 対応ブラウザではwasmdroidを別タブで開く
- Android側でAPKを再選択してインストールする案内

## 重要な制限
この試験版はAPKをwasmdroidへ自動転送しません。別オリジンのWebサイトへローカルファイルを自動で渡すことはできないため、Android実行環境側で同じAPKを選び直す必要があります。

wasmdroidの公式READMEでは、PCのChrome/Edge/Firefox/Opera、AndroidスマートフォンのChromeが対象とされています。iPhone・iPadは未対応です。WebAssemblyのJSPI機能とWebGL2、約2.5〜2.8GB以上のタブメモリが必要で、ARM64アプリのみ対応します。iPadOS版ChromeもiPadOS上で動作するため、この未対応制限を回避できません。

このサイト自体はiPadでも表示できますが、iPad上でAPKを実行する機能はまだありません。iPad対応にはwasmdroidとは別の実行エンジンが必要です。

## 次の開発段階
1. Androidスマホ・PCでwasmdroidの起動とAPK実行を検証
2. iPadOSで動作可能な別のWebAssembly実行方式を調査・試作
3. セッション保存と復元のUI
4. 対応APK形式・ABIの事前チェック

## License
このランチャーのコードはMIT License。wasmdroid、Android/LineageOS、関連コンポーネントは各プロジェクトのライセンスに従います。
