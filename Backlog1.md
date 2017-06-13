# TODO Shortlist
- [ ] programatically load/save users to ForgeRock in ForgeRockUsersDao class.
  - [ ] choose json library/or manual
  - [ ] choose http library

# Done
## Sprint 5
- [x] install ForgeRock OpenIDM from
  - download after registration - https://www.forgerock.com/downloads/download-openidm-trial-downloading/
  - how to install - https://backstage.forgerock.com/docs/idm/5/install-guide
  - start local ForgeRock server
    ```
    cd openidm
    startup.bat
    ```
- [x] connect to ForgeRock OpenIDM 
  - private network instance at `http://dcs-xps:8080` with
    default user: `openidm-admin`
    default pass: `openidm-admin`
    - [x] manually
    - [x] programatically - http://dcs-xps:8080/admin/#apiExplorer
  - local instance at http://localhost:8080
    - [x] manually
    - [x] programatically - http://localhost:8080/admin/#apiExplorer
  - secure local instance at https://localhost:8443
    - [x] manually
    - [x] programatically - https://localhost:8443/admin/#apiExplorer
- use [curl]() to list all the users
  - windows
  ```
  curl -X GET ^
   --header 'Accept: application/json' ^
   --header 'X-Requested-With: Swagger-UI' ^
   --header "X-OpenIDM-Username: openidm-admin" ^
   --header "X-OpenIDM-Password: openidm-admin" ^
   "http://dcs-xps:8080/openidm/managed/user?_prettyPrint=true&_queryId=query-all"
  ```
  - linux/OSX
  ```
  curl -X GET \
  --header 'Accept: application/json' \
  --header 'X-Requested-With: Swagger-UI' \
  --header "X-OpenIDM-Username: openidm-admin" \
  --header "X-OpenIDM-Password: openidm-admin" \
  "http://dcs-xps:8080/openidm/managed/user?_prettyPrint=true&_queryId=query-all"
  ```
- create user
  - linux/OSX
  ```
  curl -X PUT \
  --header 'Content-Type: application/json' \
  --header 'Accept: application/json' \
  --header 'If-None-Match: *' \
  --header 'X-Requested-With: Swagger-UI' \
  --header "X-OpenIDM-Username: openidm-admin" \
  --header "X-OpenIDM-Password: openidm-admin" \
  -d '{
    "_id": "3242", 
    "mail": "PUTstefan@gmail.com", 
    "userName": "PUTstefan", 
    "sn": "sn3242", 
    "givenName": "PUTstefan2name" 
  }' 'http://10.3.67.68:8080/openidm/managed/user/105'
  ```
    - windows
  ```
  curl -X PUT ^
  --header 'Content-Type: application/json' ^
  --header 'Accept: application/json' ^
  --header 'If-None-Match: *' ^
  --header "X-OpenIDM-Username: openidm-admin" ^
  --header "X-OpenIDM-Password: openidm-admin" ^
  --header 'X-Requested-With: Swagger-UI' ^
  -d '{ ^
    "_id": "204", ^
    "mail": "raisercostin+dcsi4@gmail.com", ^
    "userName": "costin4", ^
    "sn": "sn204", ^
    "givenName": "costin4name" ^
  }' ^
  'http://dcs-xps:8080/openidm/managed/user/204'
  ```
# Sprints
## Sprint 1
### Basics of Computer Security
   - presentation: https://drive.google.com/drive/folders/0B4xJ6jT06hywTkphbnlzSllPOTA
### Meeting Notes
  - presentation - https://drive.google.com/open?id=1hNr-M8HO-XaX1WuUxEnpwqCpdz-0Hzz95aEq2i8W4OA
  - books
    - Kent Beck - Test Driven Development - read chapter 2
    - Andrew Hunt - Pragmatic Programmer
    - Robert Martin - Clean Code
    - Tom DeMarco - The Deadline
  - concepts
    - [[Convention Over Configuration]]
    - [[principle:PLS]]
    - https://en.wikipedia.org/wiki/List_of_software_development_philosophies

## Sprint 1-4
- [x] read username and email columns
- [x] read ignoring a header
- [x] read with swapped columns but with same names: username, email, ...
- [x] Import 100 users from a csv file ( http://edoceo.com/utilitas/csv-file-format )
    - [x] Project built with maven.
    - [x] Make a test with junit that checks user creation.
    - [x] Make test pass.
    - [x] csv library
        ~ stackoverflow.com > Questions > 10462507 > Any-good-library-to-read-and-write-csv-files
    - [x] read users from a file
    - [x] write users to a file
- [x] Export 100 users to a csv file.
- [x] Generate 100 users to a csv file.
## Sprint 2
  - [ ] - add the project to `user/<username>` branch. The project means: pom.xml, java sources and java test sources.
  - [ ] - to read Chapter 2 from Test Driven Development
## Sprint 3
  - [ ] - read csv files. Some advice: https://dzone.com/articles/how-to-read-csv-files-in-java
## Sprint 4
  - [ ] configure Travis [[Continuous Integration]] Server
  - [ ] CsvExporter and CsvExporter2 to merge (according to DRY)
  - [ ] add headers with username/email to csv, to survive column addition/deletion/move
      ```
      username,count,email,bla bla,dada
      a,1,ae,a,a
      b,2,be,b,b
      c,3,ce,c,c
      ```
  - [ ] optional - try to merge after file/folder renames/movement.
## Sprint 5
- Comenzi:
```
cat c:\tools\cmder\config\.history
#git checkout -b user/andrei origin/user/costin
mvn eclipse:eclipse
git checkout origin/user/costindfsasdfas
git checkout -b user/andrei origin/user/costingdsfgfdsgd
git checkout master
git merge user/costin
git commit -am "refactored"
curl
curl -X GET --header 'Accept: application/json' --header 'X-Requested-With: Swagger-UI' 'http://dcs-xps:8080/openidm/managed/user?_queryId=query-all'
 --header "X-OpenIDM-Username: openidm-admin" \
 --header "X-OpenIDM-Password: openidm-admin"
mvn eclipse:eclipse -DdownloadSources
#git checkout -b user/andrei origin/user/costingdsfgfdsgd
#git checkout -b user/andrei origin/user/costingit pull
git add -A
git status
git commit -am "improve features"
git push
git pull
git branch -a
curl -X GET ^
curl -X PUT --header 'Content-Type: application/json' --header 'Accept: application/json' --header 'If-None-Match: *' --header 'X-Requested-With: Swagger-UI' -d '{ \
 "_id": "200", \
 "mail": "raisercostin+dcsi3%40gmail.com", \
 "userName": "costin3", \
 "sn": "sn200", \
 "givenName": "costin3name" \
---------------------------
cmd
```

# Ideas
## First time running
1. Go to the project path using:  
`cd %PATH%`
2. Be aware that the project was cleaned so you should compile it first.  
`mvn compile exec:java -Dexec.mainClass=ro.dcsi.internship.App`
3. Setup the project to work with your IDE. For eclipse, use:  
`mvn eclipse:eclipse`


## Backlog
- prereq 
    - java installed 
        - to start idm server 

    - maven installed 
        - to have a prj with maven 

    - cmder installed for windows 
        - to be able to use curl like in bash 

    - git installed 
        - to have curl 

- check server 
    - install idm 
        - [~ https://www.forgerock.com/downloads/download-openidm-trial-downloading/ ](https://www.forgerock.com/downloads/download-openidm-trial-downloading/)
        - [~ https://backstage.forgerock.com/docs/idm/5/install-guide ](https://backstage.forgerock.com/docs/idm/5/install-guide)

    - check connection 
        - server 
            - [~ http://localhost:8080 ](http://localhost:8080/)
            - [~ https://localhost:8443 ](https://localhost:8443/)
        - user 
            - openidm-admin 
        - pass 
            - openidm-admin 

- What can be fixed from a security point of view? 
    - change the admin password 
    - change the admin username 
    - remove access via http 
    - use a secure connection 
        - add access via https 

- start a maven project 
    - [~ https://start.spring.io/ ](https://start.spring.io/)
    - maven-archetype-quickstart 
    - mvn archetype:generate 
        - options 
            - java8 
                - java8 
                - 7: remote -&gt; org.spilth:java8-junit4-quickstart 
                - 2 

            - quickstart 
                - maven-archetype-quickstart 

        - config 
            - groupId: ro.roweb.dcsi 
            - artifactId: intern 
            - version: 1.0-SNAPSHOT 
            - package: ro.roweb.dcsi 

    - choose the best generated one 
        - compare via totalcmd 
            - folders 
            - files 
            - change some 

    - generate eclipse project for maven 
    - import project in eclipse 
    - stake on ide wars 
        - eclipse 
        - IntelliJ IDEA 
        - netbeans 

- start adding git versioning 
- Import 100 users from a csv file. 
    - Project built with maven. 
    - Make a test with junit that checks user creation. 
    - Make test pass. 
    - csv library 
        - [~ stackoverflow.com &gt; Questions &gt; 10462507 &gt; Any-good-library-to-read-and-write-csv-files ](http://stackoverflow.com/questions/10462507/any-good-library-to-read-and-write-csv-files)

- Export 100 users to a csv file. 
- What if we have 1 000 000 users? 
- Add cli client. A console with some parameters. 
- steps 
    - GET http 
        - +HTTP 
            - app security 
                - user 
                    - identity 
                    - authentication 
                    - authorization 

            - infrastructure security 
                - PKI arhitecture 
                - SSL 
                - TLS 

    - GET REST json 
        - +JSON 
        - +REST 

    - PUT/CREATE 
        - +refactor 

    - CRUD SWAGGER 
        - YML 
        - as document 
        - as client 
        - as server 

    - HATEOAS 
        - [~ https://spring.io/understanding/HATEOAS ](https://spring.io/understanding/HATEOAS)
        - [~ https://martinfowler.com/articles/richardsonMaturityModel.html ](https://martinfowler.com/articles/richardsonMaturityModel.html)
