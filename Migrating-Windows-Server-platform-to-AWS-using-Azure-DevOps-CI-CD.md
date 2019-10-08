# Scope:
The Project scope is to migrate our platform which is based on .Net from Rackspace Cloud to AWS Infrastructure to avail the freedom of Auto-Scaling the infrastructure based on the user traffic.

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

### Powershell Scripts:

**#Add to AZ deployment grp**

Passing the unattended parameter here to install the agent without any input needed.

> `<`Copy Paste your Azure DevOps Target Group poweshell script`>` --unattended --auth PAT --token <Your_PAT_Token>; Remove-Item $agentZip;

**#Setting DNS IP**

$dnsserver = ("172.10.x.x","172.10.x1.x1")
Get-WmiObject -Class Win32_NetworkAdapterConfiguration -Filter IPEnabled=TRUE | Invoke-WmiMethod -Name SetDNSServerSearchOrder -ArgumentList (,$dnsserver)
 
#Pass Domain Creds
$username = "admin"
$password = "_Yourpassword_" | ConvertTo-SecureString -AsPlainText -Force
$cred = New-Object -typename System.Management.Automation.PSCredential($username, $password)

**#Azure DevOps REST API - Release Deployment:**

Initializing the Release by calling the AZ Rest API using the definition ID. Currently we configured the branch to deploy the API site to IIS website.


Start-Sleep 30 _//Delaying the release by 30 seconds for the AZ agent setup completion._
 
$b='{"definitionId": `YOUR_Definition_ID`,"description": "Creating Sample release","artifacts": [{"alias": "`Project_Aliases`","instanceReference": {"id": "`6`","name": null}}],"isDraft": false,"reason": "testing","manualEnvironments": null}'
$user="`YOUR_USERNAME`"
$token="`YOUR_TOKEN`"
$base64AuthInfo = [Convert]::ToBase64String([Text.Encoding]::ASCII.GetBytes("${user}:${token}"))
 
$Uri = "https://vsrm.dev.azure.com/<`ORGANISATION_NAME`>/<`PROJECT_NAME`>/_apis/release/releases?api-version=5.01"
$buildresponse = Invoke-RestMethod -Method Post -UseDefaultCredentials -ContentType application/json -Uri $Uri -Body $b -Headers @{Authorization=("Basic {0}" -f $base64AuthInfo)}

**#Adding the server to AD**

#Pass Domain Creds
$username = "admin"
$password = "_Yourpassword_" | ConvertTo-SecureString -AsPlainText -Force
$cred = New-Object -typename System.Management.Automation.PSCredential($username, $password)

Try {
Add-Computer -DomainName `YOUR_DOMAIN` -OUPath "OU=Computers,OU=`YOUR_OU`,DC=`YOUR_DOMAIN`,DC=`local`" -Options JoinWithNewName,AccountCreate -Credential $cred -Force -Restart -erroraction 'stop'
}
Catch{
echo $_.Exception | Out-File c:\temp\error-joindomain.txt -Append
}