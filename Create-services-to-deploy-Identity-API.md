The following needs to be created before installing the SQL Server on RDS and deploying the Web API to AWS: a VPC, a Lambda function, and a HTTP API in AWS API Gateway. 

The following are the steps to create these services.

1. Create a VPC with the following:
   * **Name** - (Enter a name)
   * **IPv4 CIDR block** - 10.0.0.0/16
   * **IPv6 CIDR block** - No IPv6 CIDR block
   * **Tenancy** - Default
   * **Tags** - (Nothing to change)
2. After the VPC is created, click Edit DNS hostnames in the Actions dropdown and set DNS hostnames to Enabled and click Save changes
3. Next create a public subnet and a private subnet with the following details and Click Create subnet:
   * VPC ID - (ID of the VPC in step 1)
   * Public subnet - 
     * **Subnet name** - (Enter a name)
     * **Availability Zone** - (select one AZ)
     * **IPv4 CIDR block** - 10.0.0.0/24
     * **IPv4 Subnet CIDR block** - 10.0.32.0/20
   * Private subnet - 
     * **Subnet name** - (Enter a name)
     * **Availability Zone** - (select one AZ)
     * **IPv4 CIDR block** - 10.0.0.0/24
     * **IPv4 Subnet CIDR block** - 10.0.64.0/20
4. Next within the VPC, create an internet gateway with the following:
   * **Name tag** - (Enter a name)
5. Attach the internet gateway to the VPC that was created by clicking Actions -> Attach to VPC and choosing the name of the VPC.
6. Within the VPC, create a NAT gateway with the following:
   * **Name** - (Enter a name)
   * **Subnet** - (Choose the public subnet created)
   * **Connectivity type** - Public
   * **Elastic IP allocation ID** - Click Allocate Elastic IP
7. Within the VPC, configure the route table to be private
   * Click the edit icon and enter a name.
   * Click Edit routes in the Routes tab.
   * Click Add route and enter the following details and save the change:
      * **Destination** - 0.0.0.0/0
      * **Target** - Select NAT Gateway and then select the NAT gateway created above
8. Within the VPC, create new route table for the public subnet with the following:
   * **Name** - (Enter a name)
   * **VPC** - (ID of the VPC in step 1)
9. Click Add route and enter the following details and save the change:
   * **Destination** - 0.0.0.0/0
   * **Target** - Select NAT Gateway and then select the NAT gateway created above
10. Click Subnet Associations tab and Edit subnet associations in table created and select the public subnet and click Save  