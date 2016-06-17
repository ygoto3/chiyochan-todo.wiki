DB の schema を作成する
---

MySQLWorkbench で設定し、 `Forward Engineer SQL CREATE Script` で `Export` する

ファイル名は `create_tables.sql` とでもしておき、 `./schama` ディレクトリに保存する

Dockerfile を作る
---

```
FROM mysql:5.6

EXPOSE 3306

RUN mkdir /var/schema
```

Build する
---

```
$ docker build -t todo-mysql .
```

Run する
---

./schema ディレクトリをマウントする

```
$ docker run --privileged -td -p 3306:3306 -v ./schema:/var/schema --name todo-mysql todo-mysql /sbin/init
```

todo-mysql コンテナで sh を実行する
---

```
$ docker exec -it todo-mysql /bin/sh
```

mysql を実行
---

```
$ mysql -u root
```

データベースを作成
---

```
CREATE DATABESE todo;
```

ユーザーに権限を与える
---

```
GRANT ALL PRIVILEGES ON todo.* TO todo@`%` IDENTIFIED BY 'todo';
```

mysql を抜けて create_tables の SQL を流し込む
---

```
$ cd /var/schema
$ mysql -u root < ./create_tables.sql
```

コンテナから抜けてコミットする
---

```
$ docker commit todo-mysql todo-mysql:20160617
```