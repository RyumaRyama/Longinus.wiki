## コンテナとイメージの削除とリビルド
### 全コンテナとイメージの強制削除
```
docker rm $(docker ps -q -a) -f
docker rmi $(docker images -q) -f
```
BuildしてRun
```
docker-compose up --build
```
https://stackoverflow.com/questions/50090012/how-do-i-run-rails-in-docker-pgconnectionbad-could-not-translate-host-namp

### 不要なコンテナとイメージの削除
```
docker container prune
docker image prune
```

### 使われていない全Dockerリソースの削除
```
docker system prune
```

### コンテナ単位のシステムリソースの利用状況の取得
```
docker container status
```

## コンテナの停止
全コンテナの一括停止
```
docker stop $(docker ps -q)
```
https://yukun.info/docker-delete-all-containers-images/