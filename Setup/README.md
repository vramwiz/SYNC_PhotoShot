# 写真撮影（SYNC_PhotoShot）

AviUtl2の映像に、カメラのライブビューとシャッター演出を加えるフィルタープラグインです。

## インストール・更新

1. AviUtl2を終了します。
2. `SYNC_PhotoShot.zip` を展開し、中の `SYNC_PhotoShot` フォルダーを `C:\ProgramData\aviutl2\Plugin` へコピーします。更新も同じ場所へ上書きします。
3. AviUtl2を起動し、対象映像に **SYNC → 写真撮影** を追加します。

## 使い方

1. 「カメラ種類」を選び、位置・倍率・角度と「カメラ・枠色」を設定します。
2. 「撮影前」「撮影中」「撮影」で、登場からシャッター、退場までの演出を調整します。
3. 再生またはシークして画角とタイミングを確認します。

スマートフォンは縦・横のライブビューと立体ケースを表示します。コンパクトデジタルカメラ・一眼レフ・インスタントカメラは全画面ファインダーを使います。カメラ別のシャッター音はプラグインが合成し、「シャッター音量」で調整できます。

詳しい使い方と動作例は [PhotoShotのリポジトリ](https://github.com/vramwiz/SYNC_PhotoShot) を参照してください。

## アンインストール

AviUtl2を終了し、インストール先の `SYNC_PhotoShot` フォルダーから、このZIPに同梱されたファイルを削除します。

## ライセンス

PhotoShot独自コードは GNU GPL v3（GPL-3.0-only）で公開しています。同梱の [LICENSE.md](LICENSE.md) と [COMPONENT_NOTICES.md](COMPONENT_NOTICES.md) を参照してください。
