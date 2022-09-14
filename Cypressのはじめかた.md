# Cypress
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
npm install cypress
```
### 起動
```
npx cypress open
```

## E2Eテストをはじめる
### 起動画面で左側の「E2E Testing」ボタンをクリック
![スクリーンショット 2022-09-14 8 59 18](https://user-images.githubusercontent.com/63833294/190029888-45969383-7c09-42d5-a9f6-e788695de1b5.png)

### 「Configuration Files」画面の下側の「Continue」ボタンをクリック
![スクリーンショット 2022-09-14 9 01 37](https://user-images.githubusercontent.com/63833294/190030227-7a8ec120-cef8-4d30-bebf-4b911e683ca7.png)

### ブラウザを選択して、「Start E2E」ボタンをクリック
![スクリーンショット 2022-09-14 9 05 42](https://user-images.githubusercontent.com/63833294/190030547-357c4d38-288a-47f3-99b7-44cf23684843.png)

### 右側の「Create new empty spec」ボタンをクリック
![スクリーンショット 2022-09-14 9 07 14](https://user-images.githubusercontent.com/63833294/190030602-52aadda3-7be2-4d78-89dc-5b165718e1b8.png)

### ファイル名を入力して「Create Spec」ボタンをクリック
![スクリーンショット 2022-09-14 9 08 59](https://user-images.githubusercontent.com/63833294/190030760-58bf9b6a-e184-42f7-8035-768f2c3dfbe4.png)

### 「Okay, run the spec」ボタンをクリック
![スクリーンショット 2022-09-14 9 09 19](https://user-images.githubusercontent.com/63833294/190030814-7db1b101-1918-4b69-827d-1003f202f74c.png)

### 実行画面
Specファイル(cypress/e2e/spec.cy.js)を任意のエディタで開いて、スクリプトを記述していく  
実行画面を表示した状態でスクリプトを修正すると、自動的にテストが再実行される
![スクリーンショット 2022-09-14 9 10 43](https://user-images.githubusercontent.com/63833294/190030984-266fe6d9-d2de-4924-bc7d-3b80b48ccbb3.png)


