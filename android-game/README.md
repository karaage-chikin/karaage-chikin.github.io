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
この試験版はwasmdroid公式環境を開くランチャーです。エラー診断はユーザーが症状を選択すると対処法を表示します。外部サイトの内部エラーを自動取得する機能ではありません。APKはこのページから自動転送せず、Android起動後にwasmdroidのAPK-Installから選びます。wasmdroid公式READMEの手順に従い、Android 15/16/17を選んでStartを押し、APKをドロップまたはファイル選択してインストールします。対応形式はAPK / APKS / XAPK / APKMです。

wasmdroidの公式READMEでは、PCのChrome/Edge/Firefox/Opera、AndroidスマートフォンのChromeが対象とされています。iPhone・iPadは未対応です。WebAssemblyのJSPI機能とWebGL2、約2.5〜2.8GB以上のタブメモリが必要で、ARM64アプリのみ対応します。iPadOS版ChromeもiPadOS上で動作するため、この未対応制限を回避できません。

このサイト自体はiPadでも表示できますが、iPad上でAPKを実行する機能はまだありません。iPad対応にはwasmdroidとは別の実行エンジンが必要です。

## 次の開発段階
1. Androidスマホでwasmdroid起動・APKインストールを実機検証
2. エラー表示とトラブルシューティングを改善
3. セッション保存と復元のUI
4. iPadOSで動作可能な別のWebAssembly実行方式を調査・試作

## License
このランチャーのコードはMIT License。wasmdroid、Android/LineageOS、関連コンポーネントは各プロジェクトのライセンスに従います。
