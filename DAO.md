In computer software, a data access object (DAO) is a pattern that provides an abstract interface to some type of database or other persistence mechanism. By mapping application calls to the persistence layer, the DAO provides some specific data operations without exposing details of the database.

Currently there is support for:
+ [Redis](https://github.com/ameksike/ksmf/blob/main/src/dao/DAORedis.js)
+ [Sequelize](https://github.com/ameksike/ksmf/blob/main/src/dao/DAOSequelize.js)

## Sequelize
[Sequelize](https://sequelize.org/master/index.html) is a promise-based Node.js ORM for Postgres, MySQL, MariaDB, SQLite and Microsoft SQL Server. It features solid transaction support, relations, eager and lazy loading, read replication and more.
