Deverá instalar a base de dados Elastic Search e na mesma correr os comandos abaixo para criação da tabela de grupos e da tabela de utilizadores.

* `curl -X PUT http://localhost:9200/groups`
* `curl -X PUT http://localhost:9200/users`

Com a base de dados instalada deverá descarregar a aplicação através da página do github. Poderá fazer clone com o comando abaixo

* `git clone https://github.com/antmps/PI-1920i-LI51N-G09.git`

Na pasta da aplicação deverá fazer a instalação dos módulos npm utilizando o comando abaixo.

* `npm install`

Para correr a aplicação deverá correr o comando abaixo

* `npm run -script build&npm start`
