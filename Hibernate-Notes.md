JPA is a specification, while Hibernate is an implementation of that specification.

Hibernate is an ORM Framework, that is used for mapping real world objects with relational databases.

Image<>

Setup:

There are two main files in Hibernate:
1. hibernate.cfg.xml - This is a must have file for the Hibernate as its responsible for the Framework to connect to the Database and manage the sessions.
2. <Name>.hbm.xml -  This file is optional that defines the structure of the table. If we are using annotations then this is not required.

hibernate.cfg.xml:

* hibernate.connection.driver_class - JDBC driver class, that is used to connect to the database server
* hibernate.connection.url -  JDBC URL
* hibernate.connection.username	database user name
* hibernate.connection.password	database user password
* hibernate.connection.pool_size	maximum number of pooled connections

these are the main properties: more properties can be found at 
http://docs.jboss.org/hibernate/core/3.3/reference/en/html/session-configuration.html

