# PrestaShop_Installation_Using_AWS


<h2>Description</h2>
This project documents the deployment of a PrestaShop e-commerce application on AWS using only Free Tier–eligible resources. It covers configuration, installation, troubleshooting, and final validation.
<br />


<h2>Environments and Utilities Used</h2>

- <b>Amazon Web Services(AWS)<b>

- <b>EC2 (Ubuntu 22.04 TLS)</b>

- <b>RDB MySQL</b>

- <b>Apache</b>

- <b>Metasploit Framework</b>

- <b>Apache2</b> 

<h2>Project walk-through:</h2>

<p align="center">
  
An EC2 instance was launched with the following configuration:
Name: Prestashop-server,
AMI: Ubuntu Server 22.04 LTS,
Instance type: t4.micro,
Key pair: prestashop-key.pem,
Storage: 8 GB gp3,
Public IP: Enabled,
Security group (prestashop-sg),
SSH (22): My IP,
HTTP (80): Anywhere,
HTTPS (443): Anywhere <br/>

<img src="https://i.imgur.com/YDxNkDn.png" height="80%" width="80%" alt="PrestaShopInstall"/>
<img src="https://i.imgur.com/3GWxLLM.png" height="80%" width="80%" alt="PrestaShopInstall"/>
<img src="https://i.imgur.com/7Bpbdd7.png" height="80%" width="80%" alt="PrestaShopInstall"/>
<br />
<br />
After the EC2 instance was created, a MySQL database was provisioned using Amazon RDS under the Free Tier. The database instance was created with a custom identifier, admin credentials, the default VPC, and a dedicated security group. During security group configuration, an inbound rule conflict was encountered due to mixing CIDR and security-group–based rules on port 3306. This was resolved by removing the public CIDR rule and restricting MySQL access to the EC2 security group only, ensuring secure communication between the application server and the database.

  <br/>
<img src="https://i.imgur.com/twPXPyF.png" height="80%" width="80%" alt="PrestaShopInstall"/>
<img src="https://i.imgur.com/5wmt5h2.png" height="80%" width="80%" alt="PrestaShopInstall"/>
<img src="https://i.imgur.com/sRoRawT.png" height="80%" width="80%" alt="PrestaShopInstall"/>
<br />
<br />
The next step involved connecting to the EC2 instance using EC2 Instance Connect and preparing the server environment. System packages were updated.  <br/>
<img src="https://i.imgur.com/18PecKu.png" height="80%" width="80%" alt="PrestaShopInstall"/>


<br />
<br />
Apache was installed and started, and PHP with all required extensions was installed to support PrestaShop. PrestaShop version 8.1.7 was then downloaded, extracted into the web root directory, and file permissions were updated to allow Apache to serve and manage application files correctly.

  <br/>
<img src="https://i.imgur.com/1IxoKPn.png" height="80%" width="80%" alt="PrestaShopInstall"/>
<br />
<br />
Screenshot here show the system update process, web server setup, and confirmation that Apache was running.  <br/>
<img src="https://i.imgur.com/k9ZvBtb.png" height="80%" width="80%" alt="PrestaShopInstall"/>

<br />
<br />
During the PrestaShop web installation, errors related to Apache mod_rewrite and the Symfony intl component were encountered. These issues were resolved by enabling the mod_rewrite module, updating the Apache configuration to allow overrides, installing the PHP intl extension, and restarting Apache.  <br/>
<img src="https://i.imgur.com/o5mzQRQ.png" height="80%" width="80%" alt="PrestaShopInstall"/>
<img src="https://i.imgur.com/M5wlvOQ.png" height="80%" width="80%" alt="PrestaShopInstall"/>
<img src="https://i.imgur.com/H7o1ER1.png" height="80%" width="80%" alt="PrestaShopInstall"/>
<br />
<br />
The associated screenshots show the installer errors and their successful resolution.  <br/>

<img src="https://i.imgur.com/epwkOWh.png" height="80%" width="80%" alt="PrestaShopInstall"/>
<br />
<br />
At the database configuration stage, the RDS endpoint and admin credentials were provided. Although the MySQL connection was successful, the specified database did not yet exist. This was resolved by allowing PrestaShop to automatically create the database, after which the installation completed successfully.  <br/>

<img src="https://i.imgur.com/uG3f0yy.png" height="80%" width="80%" alt="PrestaShopInstall">
<img src="https://i.imgur.com/Stt7t60.png" height="80%" width="80%" alt="PrestaShopInstall"/>
<img src="https://i.imgur.com/Wpe9DTb.png" height="80%" width="80%" alt="PrestaShopInstall"/>

The associated screenshots show the installer errors and their successful resolution.  <br/>

<img src="https://i.imgur.com/epwkOWh.png" height="80%" width="80%" alt="PrestaShopInstall"/>
<br />
<br />
After installation, post-deployment cleanup was performed by deleting the installer directory and renaming the automatically generated admin folder to improve security.
<img src="https://i.imgur.com/CZFqIdV.png" height="80%" width="80%" alt="PrestaShopInstall"/>
<br />
<br />
Final screenshots displaying the public PrestaShop storefront and the admin login page, confirming that the application is fully operational.
<img src="https://i.imgur.com/51Bj10i.png" height="80%" width="80%" alt="PrestaShopInstall"/>
<img src="https://i.imgur.com/YUPzl1Z.png" height="80%" width="80%" alt="PrestaShopInstall"/>
<img src="https://i.imgur.com/vvdZmQN.png" height="80%" width="80%" alt="PrestaShopInstall"/>
<br />
<br />
</p>

<!--
 ```diff
- text in red
+ text in green
! text in orange
# text in gray
@@ text in purple (and bold)@@
```
--!>
