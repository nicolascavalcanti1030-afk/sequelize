# API REST com Node.js, Express & Sequelize (ORM)

Uma API RESTful desenvolvida com **Node.js, Express e Sequelize ORM**, utilizando o banco de dados **SQLite3** para persistência leve e eficiente.

O projeto exemplifica a criação de um CRUD completo com padrões de arquitetura em camadas (Controllers, Models, Services/Routes), além de utilizar a **Sequelize-CLI** para gerenciamento de banco de dados via migrations e seeders.

---

##  Tecnologias e Ferramentas

![NodeJS](https://img.shields.io/badge/Node.js-18.x+-6DA55F?style=for-the-badge&logo=node.js&logoColor=white)
![Express](https://img.shields.io/badge/Express-4.18.2-000000?style=for-the-badge&logo=express&logoColor=white)
![Sequelize](https://img.shields.io/badge/Sequelize-6.32.1-52B0E7?style=for-the-badge&logo=sequelize&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite3-5.1.6-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
![Nodemon](https://img.shields.io/badge/Nodemon-3.0.1-76D04B?style=for-the-badge&logo=nodemon&logoColor=white)

---

##  Destaques da Arquitetura

- **Abstração de Banco de Dados (ORM):** Manipulação e consultas de banco de dados relacional via métodos do Sequelize em JavaScript purinho, sem necessidade de escrever SQL cru (*raw queries*).
- **Controle de Versão do Banco (Migrations):** Evolução estrutural do esquema de tabelas documentada e versionada usando `sequelize-cli`.
- **Arquitetura Organizacional:** Separação limpa de responsabilidades entre rotas, controladores (`controllers`) e modelos (`models`).
- **Standard Code Quality:** Verificação de padrões de código com **ESLint**.

---

