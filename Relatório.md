# Estrutura

 A aplicação CIBORG é uma aplicação web que nos permite efectuar a pesquisa de informação sobre jogos de tabuleiro tendo como fonte de informação a API Board Game Atlas. Para além da pesquisa é possível organizar os jogos por grupos sendo para tal utilizada uma base de dados local ElasticSearch. Os grupos são criados por cada utilizador e como tal os utilizadores apenas tem acesso aos grupos por si criados, sendo isto assegurado através de um sistema de login.

### Estrutura – Servidor

 A aplicação é iniciada a partir do servidor e é nesta parte que toda a informação é obtida, seja informação vinda da API ou informação vinda da base de dados local. 

 O servidor, iniciado em ciborg-server, recebe a informação da API da aplicação, ciborg-web-api. Para tal é passada a este módulo uma instância do router do módulo de express que é importado.
 Em ciborg-web-api são mapeadas as rotas no router que lhe é passado. As rotas estão ligadas às várias funções que se encontram neste módulo que efectuam os pedidos ao módulo ciborg-services. As respostas são tratadas em ciborg-web-api, quer sejam respostas em que o pedido tenha sido efectuado com sucesso ou insucesso.

 O módulo ciborg-services serve como um ponto de junção de dados e gestão dos pedidos, pois é aqui que os pedidos são encaminhados para a base de dados ou para API Board Game Atlas. 
Este módulo encontra-se ligado a outros dois módulos de onde obtém a informação, board-games-data referente à informação que obtida através da API Board Games Atlas e ciborg-db referente à informação da base de dados local.
Os módulos ciborg-db e board-games-data servem para efectuar os pedidos às bases de dados. Os pedidos são efectuados utilizando Promises, através da importação do módulo npm referente.

 
 Para além da obtenção da informação o servidor também efectua a gestão de autenticação dos utilizadores.
O módulo auth-web-api efectua esta gestão utilizando o módulo npm passport. Aqui é gerido as sessões dos utilizadores, o acesso e saída e o registo de utilizadores. Este módulo tem efectua o registo das rotas referentes à autenticação no router que lhe é passado pelo servidor. Para além do router também recebe uma instância de auth-service e do módulo npm express.
Em auth-service é feito os pedidos de registo e obtenção de informação na base de dados local, sendo estes pedidos feitos ao módulo já referenciado anteriormente, ciborg-db.

O servidor também inicia toda a estrutura referente ao lado do cliente que é explicada abaixo.


### Estrutura – Cliente

 A estrutura do cliente é iniciada em entry onde o processo do cliente é iniciado. Aqui é carregado toda a parte visual da página utilizando o módulo bootstrap, o ficheiro css da aplicação, os templates referentes às várias páginas da aplicação bem como imagens. 
Neste módulo é tratado toda a lógica da página do cliente sendo que a partir de hashes presentes na página inicial, a página é reconstruída conforme o que utilizador pretender visualizar e tendo em conta os botões criados na página inicial. Todas as páginas acabam por utilizar esta restruturação da parte visual através de hashes em vez de âncoras.
Este módulo utiliza ainda os módulos games-data e groups-data para obtenção de alguns dados directamente da API Ciborg. É utilizado aqui também os vários handlers criados, games que efectua a gestão do botão de procura e listagem dos jogos. Os handlers login e logout efectuam o tratamento dos pedidos de autenticação ao servidor tanto para acesso como para saída.
Nos módulos de acesso a dados que entry também utiliza, é efectuado os pedidos de dados ao servidor e passada a informação a entry conforme necessário.
