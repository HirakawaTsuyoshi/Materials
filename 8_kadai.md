## 8月の課題
- docker desktopは個人のメアド使うこと！
- 日報に進捗記録を残すこと
- 技術と論理的思考があると自動化方面に行けそう？Javaもいいかも

## 80番ポートが起動時に占領される場合の対処

1. ポートの使用状況の確認

    sudo lsof -i :80

2. 使用プロセスのストップ

    sudo systemctl stop apache2

（ここではこの機体でよくあるapache2を例としている）

## AWS接続コマンド

- Staging環境

ssh tsuyoshi_hirakawa@dev.marathon.rplearn.net

- Production環境

ssh tsuyoshi_hirakawa@marathon.rplearn.net

- ファイル転送コマンド（Staging環境）

scp src.zip tsuyoshi_hirakawa@dev.marathon.rplearn.net:/app/tsuyoshi_hirakawa/

scp src.zip tsuyoshi_hirakawa@marathon.rplearn.net:/app/tsuyoshi_hirakawa/

## memo
- customersの主キーはcustomer_id（自動生成）
- customersのcontactは一意制約

- Staging DBパスワード：5Rw5YDaWc5jc(もう使用不可だよ～)

- 下記はStaging環境でnpm run devを使用する際に必要になるかも
- installの履歴削除 rm -rf mode_modules
- nodemonをなんかうまく足すやつ npm install --save-dev nodemon

- ステージング環境では npm run start でうまく立ち上がったよ

- sshキーの作成

ssh-keygen -t ed25519
cd ~/.ssh/
cat id_ed25519.pub > authorized_keys
chmod 600 authorized_keys

- ymlの中身

name: ssh command
on:
  push:
    branches:
      - develop
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - id: ssh
        uses: invi5H/ssh-action@v1
        with:
          SSH_HOST: ${{ secrets.DEV_SSH_HOST }}
          SSH_PORT: ${{ secrets.DEV_SSH_PORT }}
          SSH_USER: ${{ secrets.DEV_SSH_USER }}
          SSH_KEY: ${{ secrets.DEV_SSHE_SSH_KEY }}
      - run: ssh ${{ steps.ssh.outputs.SERVER }} bash /app/tsuyoshi_hirakawa/deploy.sh tsuyoshi_hirakawa

- Github Action動作確認用コマンド（空のコミット）

git commit --allow-empty -m "deploy test"

git push origin develop

- Staging環境　登録

http://dev.marathon.rplearn.net/tsuyoshi_hirakawa/customer/add.html

- cypress実行コマンド
npx cypress run --browser chrome --spec cypress/e2e/tsuyoshi_hirakawa.*

- postgresログイン
psql -U user_tsuyoshi_hirakawa -d db_tsuyoshi_hirakawa

- postgresパスワード変更
ALTER USER user_ WITH PASSWORD '新しいパスワード';

## Github Actions 動作について

- .github/workflows/直下にymlファイルを置くことで動作の設定ができる。例えば、動作の起点とか何を実行させるのか。
- 今回は.shファイルの内容を実行をしている。この内容がうまく走るか否かの問題でした。最後の方のcypressの実行や存在しないファイル名があったため実行不可だったようです。

- pm2 startはこまめな実施は不要。気になったらpm2 listで確認しよう。

- ダウンロード用コマンド(ローカルで実施)

scp tsuyoshi_hirakawa@dev.marathon.rplearn.net:/ci/cypress/videos/tsuyoshi_hirakawa.cy.js.mp4 /Users/rksuser/Downloads/

## 本番環境側の違い

- pm2を使わないので、バックエンドの立ち上げは手動で行うこと。

- ipの下3桁が248

- secretの情報
- host:marathon.rplearn.net
- user:tsuyoshi_hirakawa
- port:22
- key:

## ymlの中身について

- これを使っていそうな感じ　→　https://github.com/invi5H/ssh-action

- ${{ steps.ssh.outputs.SERVER }}では事前に設定した情報をもとに組み立てられたコマンド文が入るようになっているよ

## 課題のまとめ（28km地点まで）

- ymlファイルの中身で実行コマンドを設定、その中に.shファイルの情報を記載。

- .shファイルには実行内容を記載していること。
- 
- 

## 30km以降の回答

- awk -F, '$6 == "A" {print $0}' learn_sql/csv/dummy.csv | wc -l
- awk -F, '30 <= $3 && $3 < 40 {print $0}' learn_sql/csv/dummy.csv | wc -l
- awk -F, '$7 ~ /example.co.jp/ {print $0}' dummy.csv | wc -l
- SELECT COUNT(*) FROM personalinformation WHERE blood_type = 'A';
- SELECT COUNT(*) FROM personalinformation WHERE 30 <= age AND age < 40;
- SELECT COUNT(*) FROM personalinformation WHERE email LIKE '%example.co.jp%';
- SELECT age,gender,COUNT(*) AS count FROM personalinformation GROUP BY age, gender ORDER BY age, gender;
- SELECT name, credit_card_expiration_date FROM personalinformation ORDER BY credit_card_expiration_date LIMIT 1;
- SELECT age / 10 * 10 AS age_group, ROUND(AVG(age), 2) AS avg_age FROM personalinformation GROUP BY age / 10 * 10 ORDER BY age_group;
- SELECT name, age, blood_type, my_number FROM personalinformation ORDER BY age, my_number;

## playwrightの便利機能

- npx playwright codegen URL(任意)：これで実操作を行ってそれの内容に沿ったテストコードを作成してくれるよ


SELECT name, age, blood_type, my_number
FROM (
    SELECT name, age, blood_type, my_number,
           ROW_NUMBER() OVER (PARTITION BY blood_type ORDER BY age DESC, my_number DESC) AS rn
    FROM personalinformation
) t
WHERE rn <= 3
ORDER BY blood_type, age ;

- masking.sh
