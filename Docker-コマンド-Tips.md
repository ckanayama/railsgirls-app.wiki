# リファレンス
Docker Documentation
https://docs.docker.com/engine/reference/commandline/docker/

# 基本一連のコマンド
### services の build を開始する  
サービスが一度構築されたあとで、デフォルトで project_service としてタグ付けされる。  
 `--no-cache` optionを使えばキャッシュを使わずにimageをbuildできる。
```
$ docker-compose build
```

### imageの一覧をみる  
docker image の一覧をみる。例えば、こんな感じ。
```
$ docker images
REPOSITORY                                      TAG                 IMAGE ID            CREATED             SIZE
railsgirls                                      latest              85e22994e07a        3 minutes ago       1.11GB
```

### docker container の起動  
サービスのcontainerを作成・開始・接続する。  
logsが流れるようになっているが、 `$ docker-compose up -d` で実行すると、バックグラウンドで起動することもできる。
```
$ docker-compose up
```

### container の一覧を見る  
起動している docker container の一覧を見る。例えば、こんな感じ。
```
$ docker container ls -a
CONTAINER ID        IMAGE                                                          COMMAND                  CREATED             STATUS                      PORTS                    NAMES
8205a30d706b        railsgirls                                                     "bash -c 'rm -f tmp/…"   3 seconds ago       Up 1 second                 0.0.0.0:3000->3000/tcp   railsgirls_railsgirls_1
eec801677c06        nouchka/sqlite3                                                "sqlite3"                3 seconds ago       Up 2 seconds                                         railsgirls_db_1
```

### docker container の停止
サービスのcontainerを停止し、 `$ docker-compose up` コマンドで作成されたcontainers, networks, volumes, images を削除する。
```
$ docker-compose down
```