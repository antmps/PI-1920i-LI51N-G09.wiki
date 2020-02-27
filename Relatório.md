# Estrutura

 A aplicação **CIBORG** é uma aplicação web que nos permite efectuar a pesquisa de informação sobre jogos de tabuleiro tendo como fonte de informação a _API_ **Board Game Atlas**. Para além da pesquisa é possível organizar os jogos por grupos sendo para tal utilizada uma base de dados local _ElasticSearch_. Os grupos são criados por cada utilizador e como tal os utilizadores apenas tem acesso aos grupos por si criados, sendo isto assegurado através de um sistema de login.

### Estrutura – Servidor

 A aplicação é iniciada a partir do servidor e é nesta parte que toda a informação é obtida, seja informação vinda da _API_ ou informação vinda da base de dados local. 

 O servidor, iniciado em ciborg-server, recebe a informação da _API_ da aplicação, _ciborg-web-api_. Para tal é passada a este módulo uma instância do router do módulo de express que é importado.
 Em _ciborg-web-api_ são mapeadas as rotas no router que lhe é passado. As rotas estão ligadas às várias funções que se encontram neste módulo que efectuam os pedidos ao módulo ciborg-services. As respostas são tratadas em _ciborg-web-api_, quer sejam respostas em que o pedido tenha sido efectuado com sucesso ou insucesso.

 O módulo _ciborg-services_ serve como um ponto de junção de dados e gestão dos pedidos, pois é aqui que os pedidos são encaminhados para a base de dados ou para _API_ **Board Game Atlas**. 
Este módulo encontra-se ligado a outros dois módulos de onde obtém a informação, _board-games-data_ referente à informação que obtida através da _API_ **Board Games Atlas** e _ciborg-db_ referente à informação da base de dados local.
Os módulos _ciborg-db_ e _board-games-data_ servem para efectuar os pedidos às bases de dados. Os pedidos são efectuados utilizando _Promises_, através da importação do módulo _npm_ referente.

 
 Para além da obtenção da informação o servidor também efectua a gestão de autenticação dos utilizadores.
O módulo _auth-web-api_ efectua esta gestão utilizando o módulo _npm passport_. Aqui é gerido as sessões dos utilizadores, o acesso e saída e o registo de utilizadores. Este módulo tem efectua o registo das rotas referentes à autenticação no router que lhe é passado pelo servidor. Para além do router também recebe uma instância de _auth-service_ e do módulo _npm express_.
Em _auth-service_ é feito os pedidos de registo e obtenção de informação na base de dados local, sendo estes pedidos feitos ao módulo já referenciado anteriormente, _ciborg-db_.

O servidor também inicia toda a estrutura referente ao lado do cliente que é explicada abaixo.


### Estrutura – Cliente

 A estrutura do cliente é iniciada em _entry_ onde o processo do cliente é iniciado. Aqui é carregado toda a parte visual da página utilizando o módulo _bootstrap_, o ficheiro _css_ da aplicação, os _templates_ referentes às várias páginas da aplicação bem como imagens. 

Neste módulo é tratado toda a lógica da página do cliente sendo que a partir de hashes presentes na página inicial, a página é reconstruída conforme o que utilizador pretender visualizar e tendo em conta os botões criados na página inicial. Todas as páginas acabam por utilizar esta restruturação da parte visual através de hashes em vez de âncoras.


Este módulo utiliza ainda os módulos _games-data_ e _groups-data_ para obtenção de alguns dados directamente da _API_ **Ciborg**. É utilizado aqui também os vários _handlers_ criados, _games_ que efectua a gestão de páginas que sejam sobre jogos, e groups que faz gestão das páginas de grupos. Os _handlers_ _login_ e _logout_ efectuam o tratamento dos pedidos de autenticação ao servidor tanto para acesso como para saída.

Nos módulos de acesso a dados que _entry_ também utiliza, é efectuado os pedidos de dados ao servidor e passada a informação a _entry_ conforme necessário.
