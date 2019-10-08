# Scope:
The Project scope is to migrate our platform which is based on .Net from Rackspace Cloud to AWS Infrastructure to avail the freedom of Auto-Scaling the infrastructure based on the Business needs.

# Planning:

I have planned to have the Infrastructure as follows:

**EC2**
* AWS Directory Services - 1
* Front End - 2
* Backend - 2

**RDS - MySQL**
* Multi-AZ Instances

**ELB**
* ELB - 2

# Implementation:

Our platform developed based on .Net, we need to use Directory Services and Windows Instances for the migration. The .Net codes for application & services are integrated with Azure DevOps for CI/CD implementation.

## Challenges:

We need to add every single server be created during Auto-Scaling to Active Directory as well as in Azure DevOps Target groups, so that we can initialize the application/service deployment.

## Solution:

To overcome this, we created a PowerShell script and added to USERDATA section in Auto scale launch configuration. When the auto-scale config deploying a server, it will execute following powershell script while initializing.

First, it will add the server to AZ Target group, then it will setup the active directory domain IP to DNS and it will execute Azure Deployment by calling Rest API invoke method.

Please add the parameters accordingly in the below scripts.

### Adding Azure DevOps Target:

**#Add to AZ deployment grp**

> `<`Copy Paste your Azure DevOps Target Group poweshell script`>` --unattended --auth PAT --token <Your_PAT_Token>; Remove-Item $agentZip;

**#Setting DNS IP**

$dnsserver = ("172.10.x.x","172.10.x1.x1")
Get-WmiObject -Class Win32_NetworkAdapterConfiguration -Filter IPEnabled=TRUE | Invoke-WmiMethod -Name SetDNSServerSearchOrder -ArgumentList (,$dnsserver)
 
#Pass Domain Creds
$username = "admin"
$password = "_Yourpassword_" | ConvertTo-SecureString -AsPlainText -Force
$cred = New-Object -typename System.Management.Automation.PSCredential($username, $password)


