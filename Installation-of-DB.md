
# Table of Contents

* [Configure Database](#configure)
* [Connect to database](#connecttodb)
* [Create schema](#create)


The Identity Web API uses a SQL Server database to manipulate client data. API endpoints connect with a database in AWS RDS. 

## [Configure Database](#configure)

1. Log in to AWS console and search RDS
2. Click create database and select Microsoft SQL Server
3. The DB instance identifier should be IdentityPM
4. Enter a username and a password to connect with the database
<br/>
<div align="center"><img src = "https://github.com/PostOShare/IdentityWebApi/assets/17848426/dc82dda1-6218-494a-a03a-6ebfb368e4fd" alt="config db" width="480px"/></div>
5. Choose create database
<br/><br/>
The database that was created can be seen as follows:
<br/><br/>
<div align="center"><img src = "https://github.com/PostOShare/IdentityWebApi/assets/17848426/bb30ab3b-ae24-4b1f-b141-999cfd8fdc6a" alt="instanceofdb" width="480px"/></div>
