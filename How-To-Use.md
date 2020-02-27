Deverá instalar a base de dados Elastic Search e na mesma correr os comandos abaixo para criação da tabela de grupos e da tabela de utilizadores.

* `curl -X PUT http://localhost:9200/groups`
* `curl -X PUT http://localhost:9200/users`

Com a base de dados instalada deverá descarregar a aplicação através da página do github. Poderá fazer clone com o comando abaixo

* `git clone https://github.com/antmps/PI-1920i-LI51N-G09.git`

Na pasta da aplicação deverá fazer a instalação dos módulos npm utilizando o comando abaixo.

* `npm install`

Para correr a aplicação deverá correr o comando abaixo

* `npm run -script build&npm start`


Se pretender popular a base de dados para usar alguns testes, deverá correr os seguintes comandos com o servidor/ aplicação a correr

* `curl -H "Content-Type: application/json" -X POST -d "{\"username\":\"bob\",\"password\":\"123\"}" http://localhost:8080/api/auth/signup`

* `curl -H "Content-Type: application/json" -X POST -d "{\"username\":\"max\",\"password\":\"456\"}" http://localhost:8080/api/auth/signup`

* `curl -H "Content-Type: application/json" -X POST -d "{\"username\":\"bob\",\"password\":\"123\"}" http://localhost:8080/api/auth/login`

* `curl -H "Content-Type: application/json" -X POST -d "{\"name\":\"group1\",\"description\":\"desc of group1\"}" http://localhost:8080/api/groups`

* `curl -H "Content-Type: application/json" -X POST -d "{\"name\":\"group2\",\"description\":\"desc of group2\"}" http://localhost:8080/api/groups`

* `curl -H "Content-Type: application/json" -X POST -d "{\"username\":\"bob\",\"password\":\"123\"}" http://localhost:8080/api/auth/logout`

* `curl -H "Content-Type: application/json" -X POST -d "{\"username\":\"max\",\"password\":\"456\"}" http://localhost:8080/api/auth/login`

* `curl -H "Content-Type: application/json" -X POST -d "{\"name\":\"group1\",\"description\":\"desc of group1\"}" http://localhost:8080/api/groups`

* `curl -H "Content-Type: application/json" -X POST -d "{\"name\":\"group2\",\"description\":\"desc of group2\"}" http://localhost:8080/api/groups`
