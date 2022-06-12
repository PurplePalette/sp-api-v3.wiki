ここでは 旧サーバー sonolus-uploader-core2 からの移行方法を書きます  
Since (maybe) no one used old version server, I write this article only for us, and we use japanese at here.

## 手順書
以下の手順に沿ってやりましょう

### 0. sonolus-fastapiが最低限稼働できる環境を用意
- 最低限必要なもの
  - MariaDBサーバー (データベース)
  - S3サーバー (ストレージ)
  - SUSサーバー (変換処理)
    - これらのコンテナに正しく環境変数が与えられている必要がある
    - Firebaseはこの処理を行うだけであれば適当な文字列を入れてOK

### 1. sonolus-fastapiのコンテナに 移行系フォルダをマウントする
- コンテナ内の /app/old/db に マウントする
  - ディレクトリ構造はこうなっている必要がある
    - /app/old/db
      - levels
        - LevelId
          - info.json
          - data.json
          - data.gz
          - cover.png
          - bgm.mp3
          - (data.sus)
            - 旧型エンジンの場合存在しない
      - users
        - userId.json
    - /app/old/asset.scp

### 2. sonolus-fastapiのコンテナのシェルにつなぐ
- PortainerでもOK、/bin/bashを rootとして実行

### 3. DBスキーマをマイグレーション
- 初回実行であれば DBをマイグレーション
  - `alembic upgrade head`
    - DBの環境変数が正しく与えられてなければここでエラーを吐く

### 4. 管理ユーザーを生成
- 初期アセットの作成者として紐づく管理ユーザーを生成する
  - `python -m seeder user`
    - Firebaseの環境変数が正しく与えられてなければここでエラーを吐く

### 4. 依存アセットをマイグレーション
- 前のデータを変換する処理は一度しか使わないはずなのにややこしく不毛なのでscpにしてある
  - `python -m seeder scp`
  - `./old/assets.scp`
    - S3とのやり取りが正しくできなければエラーを吐く

### 5. DBデータをマイグレーション
- 正しい位置にマウントしたら`/app`内で下記コマンドを実行
  - `python -m seeder transfer`
  - `./old/db`
    - STEP 1 ユーザーモデルを移行
      - ここではFirebaseユーザーの初期化処理が含まれていない(?)
        - 至急含んでほしい
    - STEP 2 レベルモデルを移行
      - scpファイルから移行で追加した pjsekai.classic等がある前提で処理される
    - S3やSUSサーバーとのやり取りが正しくできなければエラーを吐く