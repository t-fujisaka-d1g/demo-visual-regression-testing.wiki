## セットアップ
### 新しいフォルダを作って、Nodeプロジェクトを作る
```
npm init -y
```
### voltaを使っている場合は、Nodeバージョンをピン留め
```
volta pin node
```
### インストール
```
npm install reg-cli
```
### 実行
```
npx reg-cli <修正前画像を含むフォルダ>　<修正後画像を含むフォルダ> <差分画像を出力するフォルダ> -R <レポートHTMLを出力するファイルパス>
```

実行例
```
reg-cli ./after ./before ./diff -R ./index.html
```