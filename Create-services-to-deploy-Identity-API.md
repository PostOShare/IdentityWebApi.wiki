The following needs to be created before installing the SQL Server on RDS and deploying the Web API to AWS: a VPC, a Lambda function, and a HTTP API in AWS API Gateway. 

The following are the steps to create these services.

1. Create a VPC with the following:
   * **Name** - identity-vpc
   * **IPv4 CIDR block** - 10.0.0.0/16
   * **IPv6 CIDR block** - No IPv6 CIDR block
   * **Tenancy** - Default
   * **Tags** - (Nothing to change)
2. After the VPC is created, click Edit DNS hostnames in the Actions dropdown and set DNS hostnames to Enabled and click Save changes
3. Next create a public subnet and a private subnet with the following details and Click Create subnet:
   * VPC ID - (ID of the VPC in step 1)
   * Public subnet - 
     * **Subnet name** - public-subnet-1
     * **Availability Zone** - (select one AZ)
     * **IPv4 CIDR block** - 10.0.0.0/24
   * Private subnet - 
     * **Subnet name** - private-subnet-1
     * **Availability Zone** - (select one AZ)
     * **IPv4 CIDR block** - 10.0.0.0/24

