EasyDao is a lightweight, fast and flexible model and Dao code generator.
Written in Java, generate Java POJO and Dao from database.
There is no heavy weight technologies (Hibernate, JPA, etc.) and no need other tools.

# How does it work?
If you start EasyDao it will be generate Java source code from a database, and create a jar file from it. Before you start it, you have to set configuration, at least database connection. That's all!

## What you get?
Generated jar file contains you database models and Daos. **One database table is one model class, and one Dao.** For example INV_CUSTOMER table will be a Customer.java and a CustomerDao.java. Customer.java maps table fields to Java members, for example: CUS_NAME as VARCHAR2(80) will be:
    private String name;
and of course you get getters and setters.

# How to use it?

# What is the concept?