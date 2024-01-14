
# Table of Contents

* [Configure Database](#configure)
* [Connect to database](#connect-to-database)
* [Create schema](#create-schema)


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

## [Connect to database](#connecttodb)

Before connecting to the database, make sure it could be accessed from a client outside the VPC.

1. Click the database created and navigate to Connectivity & security tab.
<br/><br/>
<div align="center"><img src = "https://github.com/PostOShare/IdentityWebApi/assets/17848426/c19f9e3f-2711-44ae-bf9c-6149b541d494" alt="dbconfigconnectivity1" width="480px"/></div>
<br/><br/>
2. Check whether the Publicly accessible field is true
<br/><br/>
<div align="center"><img src = "https://github.com/PostOShare/IdentityWebApi/assets/17848426/484815da-ff36-4406-bced-d45536e69003" alt="dbconfigconnectivity2" width="480px"/></div>
<br/><br/>
3. If it is set to true, skip next steps. <br/>
4. If it is set to false, click Modify at the top. Under Connectivity > Additional configuration select Publicly accessible option.
<br/><br/>
<div align="center"><img src = "https://github.com/PostOShare/IdentityWebApi/assets/17848426/3e01eb87-e527-418d-93db-b63a6e4b8cce" alt="dbconfigconnectivity3" width="480px"/></div>
<br/><br/>
5. Click Continue <br/>
6. In the Schedule modifications, click Apply immediately and click Modify DB instance
<br/><br/>
Enable inbound traffic from MSSQL.
<br/><br/>
1. Click the database created and navigate to Connectivity & security tab
<br/><br/>
<div align="center"><img src = "https://github.com/PostOShare/IdentityWebApi/assets/17848426/c19f9e3f-2711-44ae-bf9c-6149b541d494" alt="dbconfigconnectivity1" width="480px"/></div>
<br/><br/>
2. Click the security group in the VPC security groups and click the security group
<br/><br/>
<div align="center"><img src = "https://github.com/PostOShare/IdentityWebApi/assets/17848426/d3ff95ec-b4ff-4454-ab58-1983e732d9c5" alt="dbconfigsgroup1" width="480px"/></div>
<br/><br/>
3. Click Edit inbound rules <br/>
4. Click Add rule
<br/><br/>
<div align="center"><img src = "https://github.com/PostOShare/IdentityWebApi/assets/17848426/cc7e25b1-cfb3-4304-a415-56868778dd3e" alt="dbconfigsgroup2" width="480px"/></div>
<br/><br/>
5. Set the values as MSSQL for Type and My IP for Source. Then, click Save Rule.
<br/><br/>
<div align="center"><img src = "https://github.com/PostOShare/IdentityWebApi/assets/17848426/c393abae-3c2d-46db-a834-b064a39d5f23" alt="dbconfigsgroup3" width="480px"/></div>
<br/><br/>

Finally, click the database created and navigate to Connectivity & security tab. Copy the endpoint.
<br/><br/>
<div align="center"><img src = "https://github.com/PostOShare/IdentityWebApi/assets/17848426/4fde58c3-89c4-4567-bd0d-cbdedb6441e8" alt="dbconfigconnectivity4" width="480px"/></div>
<br/><br/>

Open SSMS and set the connection as follows:

* Server name: (endpoint),(port).  <br/>
* Authentication: SQL Server Authentication <br/>
* Username: Username from [Configure](#configure) <br/>
* Password: Password from [Configure](#configure) <br/>

Click Connect

<br/><br/>
<div align="center"><img src = "https://github.com/PostOShare/IdentityWebApi/assets/17848426/ea720c9b-ad26-4bfb-995c-945a8feaf0d7" alt="dbconfig" width="480px"/></div>
<br/><br/>

## [Create schema](#create)

Open the [DB Creation.sql](https://github.com/PostOShare/IdentityWebApi/blob/dev/Database%20Script/DB%20Creation.sql) file.

Click Execute.