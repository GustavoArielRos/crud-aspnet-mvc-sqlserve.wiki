* vamos agora fazer a parte da CRUD
* temos que criar um CONTROLLER para o product pois é lá  que haverá a conexão entre a view e a model
* lá são criado tanto os métodos que chamam as páginas e outras funcionalidades

* controoler
* mvc controller - empty

![image](https://github.com/GustavoArielRos/crud-aspnet-mvc-sqlserve/assets/101509337/6ebc8b40-ebd3-45c7-bd4a-1d20303a59a6)

* agora temos que criar uma VIEW para Products
* cria uma pasta em views
* nessa pasta cria um view vazio chamado "Index" nomenclatura que identifica que é a primeira página


* depois disso temos que voltar na controller e fazer que ela receba os dados do banco de dados que vem do Dbcontext

![image](https://github.com/GustavoArielRos/crud-aspnet-mvc-sqlserve/assets/101509337/b6a1ac2e-83d1-48da-9813-581f986c4410)

![image](https://github.com/GustavoArielRos/crud-aspnet-mvc-sqlserve/assets/101509337/dbd2f00f-46a6-48b7-8eeb-c00f990c2781)


* com isso podemos fazer nossa página Index
* vamos colocar primeiro para dizer que ela recebe a Lista de produtos
* e depois vamos customizar essa página 

![image](https://github.com/GustavoArielRos/crud-aspnet-mvc-sqlserve/assets/101509337/8181bca0-41af-4006-8b97-b7228f86b485)

![image](https://github.com/GustavoArielRos/crud-aspnet-mvc-sqlserve/assets/101509337/a5a0ab6c-42e5-4a45-9a04-5b19ba02e122)

* tem algumas paradas como Edit e Delete que são métodos que iremos criar ainda
