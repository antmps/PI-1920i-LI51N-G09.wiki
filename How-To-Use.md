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

* `curl -H "Content-Type: application/json" -X POST -d "{\"username\":\"bob\",\"password\":\"123\"}" http://localhost:9200/users/_doc`

* `curl -H "Content-Type: application/json" -X POST -d  "{\"username\": \"bob\",\"name\": \"g1\",\"description\": \"group1\",\"games\": [{\"id\": \"kPDxpJZ8PD\",\"name\": \"Spirit Island\",\"min_playtime\": 60,\"max_playtime\": 120},{\"id\": \"RLlDWHh7hR\",\"name\": \"Gloomhaven\", \"min_playtime\": 60,\"max_playtime\": 150}]}" http://localhost:9200/groups/_doc`

* `curl -H "Content-Type: application/json" -X POST -d "{\"username\":\"bob\",\"name\":\"g2\",\"description\": \"group2\",\"games\":[{\"id\":\"yqR4PtpO8X\",\"name\":\"Scythe\",\"min_playtime\":90,\"max_playtime\":120},{\"id\":\"6FmFeux5xH\",\"name\":\"Pandemic\",\"min_playtime\":45,\"max_playtime\":60},{\"id\":\"TAAifFP590\", \"name\":\"Root\",\"min_playtime\":60,\"max_playtime\":90}]}" http://localhost:9200/groups/_doc`