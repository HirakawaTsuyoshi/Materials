## 10月課題用メモ

- Linux操作：ファイルの作成と内容記載   
    - 空のファイル作成 -> `touch empty.txt`
    - 内容を含むファイル作成  
        ※ここでのファイル作成の実態は">"が担っている。
    
    1. 1行だけの簡単なファイル -> `echo "Hello!" > Hello.txt`  
    2. 多行入力やドキュメント -> `cat > Message.txt << 'EOF'`  
    上記を実行すると入力待ち状態になるので、記載したい内容を入力する。 
    "cat"は「標準入力をそのまま出力する」コマンドなので、改行等も可能。   
    ex.   
    apple  
    banana, grape  
    EOF(End Of Fileのこと。この記載が入力内容の終わりを示す。)
    3. コマンド出力の保存 -> `ls -l > list.txt` （とても一般的）  

- venv：virtual environment（仮想環境）のこと  
pythonにて、環境ごとにパッケージを保持するための仕組み。  
    - 仮想環境の作成 -> `python3 -m venv venv(任意の名前)`
    - 仮想環境の有効化 -> `source venv(作成したフォルダ名)/bin/activate`
    - 仮想環境の無効か -> `deactivate`

- Dockerのこと（今回の課題においての話）
    - docker-compose.ymlについて  
    下記4つのサービスを定義している。

    1. test-postgres（テスト用DB）  
    テスト用PostgreSQLデータベース。  
    ポート番号は5433

    2. prod-postgres（本番相当DB）  
    本番用PostgreSQLデータベース（本番相当）。  
    ポート番号は5434

    3. mock-api（WireMockによる外部APIモック）  
    外部API（例：Pleasanterなど）を模擬するモックサーバ。  
    ポート番号は8081  
    本番APIを使わずに、安全にテスト用レスポンスを返す環境
を構築できるのがポイント。

    4. redis（将来拡張用キャッシュ）  
    インメモリKVS（Key-Value Store）。  
    ポート番号は6380  
    今回のQA演習では将来拡張用として用意。  

    - 今回は、起動（`docker compose up -d`）することで、DBの作成やデータの流し込み、サービス起動が自動的に実行される。

#### まとめ
| 項目     | 内容                                               |
| ------ | ------------------------------------------------ |
| ファイル名  | `docker-compose.yml`                             |
| 目的     | QA演習用のテスト環境一式をDockerで再現                          |
| 主なサービス | PostgreSQL（テスト・本番相当）、WireMock、Redis              |
| 特徴     | SQL・APIレスポンスを自動初期化、ポート番号分離、永続化設定付き               |
| 起動方法   | `docker compose up -d`                           |
| 停止・削除  | `docker compose down` / `docker compose down -v` |

- 


