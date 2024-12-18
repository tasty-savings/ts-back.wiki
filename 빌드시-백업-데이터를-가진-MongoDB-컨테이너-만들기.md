## 요구사항
- MongoD 첫 빌드시 레시피 데이터가 존재하게 만들 수 있을까
  - 원본 레시피 데이터는 변할 일이 없는 데이터
  - mongoDB는 도커 컨테이너를 통해 로컬 그리고 배포서버에서 작업됨
-> 일관성을 유지하고 DB 빌드시 자동화를 위해 백업 데이터를 가지는 방법을 찾게됨

## MongoDB 컨테이너 실행

1. 몽고 디비 도커 컨테이너로 띄위기
2. json 파일을 mongo DB 컨테이너로 복사
    
    ```bash
    docker cp <로컬_JSON파일_경로> 7aaec22c5afe:/data.json
    ```
    
3. mongo DB 컨테이너에 접속
    
    ```bash
    docker exec -it mongodb-container bash
    ```
    
4. mongoimport 명령어로 데이터 임포트
    
    ```bash
    mongoimport -d <데이터베이스명> -c <컬렉션명> < /tmp/파일명.json --jsonArray
    ```
    

## 데이터 확인

1. MongoDB 쉘 접속
    
    ```bash
    mongosh
    ```
    
2. 데이터베이스 선택 및 조회
    
    ```bash
    use <데이터베이스명>
    db.<컬렉션명>.find()
    ```
    

## 백업 파일 만들기

1. mongodump를 이용해서 백업 파일 만들기
    
    ```bash
    docker exec -it mongodb mongodump --db mydb --out /data/backup
    ```
    
2. 백업본을 로컬 컴퓨터로 가져오기
    
    ```bash
    docker cp 7aaec22c5afe:/data/backup <로컬 저장 경로>
    ```
    

## 몽고디비 이미지 빌드시 초기 데이터 있게 빌드하기

1. docker-compose.yml 작성
    
    ```bash
    version: '3.8'
    
    services:
      mongodb:
        image: mongo:8.0.3
        container_name: mongodb
        ports:
          - "27017:27017"
        volumes:
          - ./temp:/data/backup
          - ./init-scripts:/docker-entrypoint-initdb.d
    ```
    
2. 빌드시 자동으로 실행될 쉘 스크립트 작성하기
    
    ```bash
    #!/bin/bash
    echo "Starting mongorestore..."
    mongorestore --db tasty-saving --collection recipe /data/backup/tasty-saving/recipe/recipe.bson
    echo "mongorestore completed."
    ```
    

MongoDB Docker Hub Document 중...
> [!Important]
> **Initializing a fresh instance**
>
>  When a container is started for the first time it will execute files with extensions `.sh` and `.js` that are found in `/docker-entrypoint-initdb.d`. Files will be executed in alphabetical order. `.js` files will be executed by `mongosh` (`mongo` on versions below 6) using the database specified by the `MONGO_INITDB_DATABASE` variable, if it is present, or `test` otherwise. You may also switch databases within the `.js` script.
    
→ MongoDB 도커 Document를 보면 컨테이너가 시작될때 `/docker-entrypoint-initdb.d`  `.sh` 그리고 `.js` 파일이 존재하면 실행시킨다.

그렇기 때문에 `/docker-entrypoint-initdb.d` 위치에 sh로 작성한 백업 명령어를 적으면 자동으로 이미지 빌드시 데이터가 존재하는 MongoDB 이미지를 실행시킬 수 있다.
    

## Reference

https://hub.docker.com/_/mongo