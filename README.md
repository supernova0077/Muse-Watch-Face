# Muse-Watch-Face

Wear OS用「モコ アナログ」文字盤の自動更新ホスティング用リポジトリです。

- `manifest.json` … ウォッチ側アップデーターが6時間ごとに確認する更新情報
- `moco-analog.apk.b64` … 文字盤APKをbase64エンコードしたもの
  （アップデーターがダウンロード後に復号し、manifestのsha256で検証します）

文字盤: アナログ針、バッテリー残量％、日付・曜日表示。
画面タッチでWear OSのMuseアプリが開きます。
