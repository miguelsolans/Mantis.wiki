## Servidores
A solução apresentada possui dois servidores com papeis distintos. A principal razão de separar as diferentes entidades intervenientes, com papeis distintos, em diferentes servidores, resolve problemas de escabilidade e performance para além de permitir organizar o código de forma a que futuramente o Software seja tolerante a modificações de forma mais eficiente.

![Architecture](https://github.com/miguelsolans/Equivalencias/blob/master/assets/images/architecture.png?raw=true)

### Backend: Servidor da API de Dados
O Servidor de Dados apresenta uma interface REST com diferentes rotas e métodos para controlar e aceder aos dados que se encontram armazenados num sistema de base de dados NoSQL, em MongoDB. Este acesso é efetuado recorrendo à framework [Mongoose](https://mongoosejs.com/), o qual nos permite definir a lógica dos dados e efetuar validação dos mesmos.
Os endpoints da API de dados deste sistema encontram-se documentos na página [Backend Routes](https://github.com/miguelsolans/Equivalencias/wiki/Backend-Routes).

### Frontend: Servidor Cliente em VueJS 
De forma a desenvolver uma aplicação Cliente para comunicar com a Interface REST, foi desenvolvido em VueJS, recorrendo a uma framework de componentes de estilo materializado designado por Vuetify. Para além disto, foram utilizadas tecnologias como VueJS Router, para lidar com diferentes páginas, e Vuex para armazenamento de dados importantes, como o token da autenticação do utilizador e outras informações que possam ser necessárias.