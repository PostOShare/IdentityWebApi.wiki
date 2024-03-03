The Identity Web API uses a SQL Server database hosted in RDS to manipulate client data. The [Lambda function](https://github.com/PostOShare/IdentityWebApi/wiki/Create-a-Lambda-function,-a-HTTP-API-and-deploy-the-Identity-API) created connects with the database in RDS. 

# Configure the database

1. Log in to AWS console and search RDS in Services
2. Click create database and select Standard create in Choose a database creation method
3. Select Microsoft SQL Server in Engine type
4. The DB instance identifier should be IdentityPM
5. Enter a username and a password to connect with the database
6. In the Virtual private cloud (VPC) select the VPC that was created
7. Set Public access to Yes
8. In VPC security group select Create New and enter a name for the security group
9. Choose create database
<br/><br/>
The database that was created can be seen as follows:
<br/><br/>
<div align="center"><img src = "https://github.com/PostOShare/IdentityWebApi/assets/17848426/bb30ab3b-ae24-4b1f-b141-999cfd8fdc6a" alt="instanceofdb" width="480px"/></div>

# Connect to the database

Enable inbound traffic from SSMS.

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

Finally, click the database created and navigate to the Connectivity & security tab. Copy the endpoint.
<br/><br/>
<div align="center"><img src = "https://github.com/PostOShare/IdentityWebApi/assets/17848426/4fde58c3-89c4-4567-bd0d-cbdedb6441e8" alt="dbconfigconnectivity4" width="480px"/></div>
<br/><br/>

Open SSMS and set the connection as follows:

* Server name: (endpoint),(port).  <br/>
* Authentication: SQL Server Authentication <br/>
* Username: Username from [Configure](#configure) <br/>
* Password: Password from [Configure](#configure) <br/>

Click Connect.

<br/><br/>
<div align="center"><img src = "https://github.com/PostOShare/IdentityWebApi/assets/17848426/ea720c9b-ad26-4bfb-995c-945a8feaf0d7" alt="dbconfig" width="480px"/></div>
<br/><br/>

# Create schema

Open the [DB Creation.sql](https://github.com/PostOShare/IdentityWebApi/blob/dev/Database%20Script/DB%20Creation.sql) file.

Click Execute.

Finally, click the database created and navigate to the Connectivity & security tab. Set Public access to No.