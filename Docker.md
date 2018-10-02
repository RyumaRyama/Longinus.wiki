# Dockerとは
- 軽量な仮想化を実現
- OSイメージを共有して複数の端末で利用可能
  - 共有されているOSイメージを取得してローカル環境で実行

# Dockerの準備
1. Docker for Macのインストール  
   1.  [docker](https://store.docker.com/editions/community/docker-ce-desktop-mac)にアクセス
   2. dmgを取得してインストール
   3. 完了すると起動する
   4. "docker version"をコマンドで実行

# 使い方メモ
## コンテナ&イメージの削除とリビルド
全コンテナとイメージの強制削除
```
docker rm $(docker ps -q -a) -f
docker rmi $(docker images -q) -f
```
BuildしてRun
```
docker-compose up --build
```

## 不要なコンテナとイメージの削除
```
docker container prune
docker image prune
```

## 使われていない全Dockerリソースの削除
```
docker system prune
```

## コンテナ単位のシステムリソースの利用状況の取得
```
docker container status
```

## コンテナの停止
全コンテナの一括停止
```
docker stop $(docker ps -q)
```

## rails newするとき
```
docker-compose run web rails new . --force
```

# 参考
- [docker rails MySQL](https://logicoffee.hatenablog.com/entry/2018/06/21/123928)
- [Docker: 全コンテナの一括停止・削除とイメージ削除 – rm, rmi](https://yukun.info/docker-delete-all-containers-images/)
- [How do I run Rails in Docker? PG::ConnectionBad could not translate host name “pg” to address: No address associated with hostname](https://stackoverflow.com/questions/50090012/how-do-i-run-rails-in-docker-pgconnectionbad-could-not-translate-host-namp)