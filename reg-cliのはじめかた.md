## セットアップ
### 新しいフォルダを作って、Nodeプロジェクトを作る
```
npm init -y
```
### インストール
```
npm install reg-cli
```
### 実行
```
npx reg-cli <修正後フォルダ>　<修正前フォルダ> <差分画像を出力するフォルダ> -R <レポートを出力するファイル>
```
```
// 例
reg-cli ./after ./before ./diff -R ./index.html
```