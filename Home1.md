STEP 1: INSTALL PYTHON
•	Download python from http://python.org/downloads/windows/ 
•	Choose to download the windows X86-64 MSI Installer
•	Install python by completing the installation wizard
•	Add python to your PATH environment variable.
1.	Setting path variable from command prompt
setx path "%path%;C:\Python27;" 
assuming that the python was installed at C:\Python27

2.	Setting path variable from computer properties.
1.	Computer->System Properties ->Advanced System Settings
2.	Click the Environment variables... button
3.	Edit PATH and append ;C:\Python27\ to the end (substitute your Python version)
4.	Click OK. Note that changes to the PATH are only reflected in command prompts opened after the change took place.
STEP 2: INSTALL PIP

•	Download get-pip.py and save the file in a folder (e.g. H:\Desktop)
•	Install pip with the following command
python <folder>\get-pip.py (e.g. python H:\Desktop\get-pip.py)
•	Install pbr as dependency:
•	pip install pbr
•	pip install python-PROJECTclient (e.g. pip install python-novaclient)
other clients
	glance
	keystone
	cinder
	swift	
	ceilometer
	heat
STEP 3: START POWERSHELL
•	Open cmd and type “powershell”
•	You can manually input the credentials

.\nova.exe --debug --os_auth_url='https://api.jiocloudservices.com:5000/v2.0/' --os_tenant_name='jiocloud_devops' --os_username='<YOUR_USERNAME'> --os_password='<YOUR_PASSWORD>' --os_region_name='RegionOne' <NOVA_COMMAND>

•	Or you can source the openrc.rc file to powershell using source-openrc.ps1 file to enter login details.






SAMPLE OPENRC FILE(openrc.rc)

#!/bin/sh

export OS_NO_CACHE='true'
export OS_TENANT_ID='<YOUR_ID>'
export OS_AUTH_URL='<YOUR_URL>'
export OS_TENANT_NAME='<YOUR_TENANT_NAME>'
export OS_USERNAME='<YOUR_USERNAME>'
export OS_PASSWORD='<YOUR_PASSWORD>'
export OS_REGION_NAME='RegionOne'

#POWERSHELL SCRIPT (source-openrc.ps1)

<#
.Synopsis
   Source an OpenStack OpenRC file.
.DESCRIPTION
   This script allows you to source an OpenRC file that can be downloaded from the 
   OpenStack dashboard. After running the script you'll be able to use the OpenStack 
   command-line tools. These need to be installed separately.
.PARAMETER LiteralPath
   The OpenRC file you downloaded from the OpenStack dashboard.
.EXAMPLE
   Source-OpenRC H:\project-openrc.sh
.LINK
   http://openstack.naturalis.nl
#>

If ($args.count -lt 1) {
    Write "Please provide an OpenRC file as argument."
    Exit
}

ElseIf ($args.count -gt 1) {
    Write "Please provide a single OpenRC file as argument."
    Exit
}

ElseIf (-Not (Test-Path $args[0])) {
    Write "The OpenRC file you specified doesn't exist!"
    Exit
}
Else {
    $openrc = $args[0]
    $error = "The file you specified doesn't seem to be a valid OpenRC file"

    # With the addition of Keystone, to use an openstack cloud you should
    # authenticate against keystone, which returns a **Token** and **Service
    # Catalog**.  The catalog contains the endpoint for all services the
    # user/tenant has access to - including nova, glance, keystone, swift.
    #
    # *NOTE*: Using the 2.0 *auth api* does not mean that compute api is 2.0.  We
    # will use the 1.1 *compute api*
    $os_tenant_name = Select-String -Path $openrc -Pattern 'OS_TENANT_NAME'
    If ($os_tenant_name) {
        $env:OS_TENANT_NAME = ([string]($os_tenant_name)).Split("=")[1].Replace("`"","")
    }
    Else {
        Write $error
        Exit
    }

    

    $os_auth_url = Select-String -Path $openrc -Pattern 'OS_AUTH_URL'
    If ($os_auth_url) {
        $env:OS_AUTH_URL = ([string]($os_auth_url)).Split("=")[1].Replace("`"","")
    }
    Else {
        Write $error
        Exit
    }

    # In addition to the owning entity (tenant), openstack stores the entity
    # performing the action as the **user**.
    $os_region_name = Select-String -Path $openrc -Pattern 'OS_REGION_NAME'
    If ($os_region_name) {
        $env:OS_REGION_NAME = ([string]($os_region_name)).Split("=")[1].Replace("`"","")
    }
    Else {
        Write $error
        Exit
    }
    
     $os_username = Select-String -Path $openrc -Pattern 'OS_USERNAME'
    If ($os_username) {
        $env:OS_USERNAME = ([string]($os_username)).Split("=")[1].Replace("`"","")
    }
    Else {
        Write $error
        Exit
    }
    
 $os_password = Select-String -Path $openrc -Pattern 'OS_PASSWORD'
    If ($os_password) {
        $env:OS_PASSWORD = ([string]($os_password)).Split("=")[1].Replace("`"","")
    }
    Else {
        Write $error
        Exit
    }
    

}

•	Save these files as openrc.rc and source-openrc.ps1 respectively
•	Go to powershell 
•	Run the script, and give the path to the downloaded RC file as an argument:
•	Go to the location where source-openrc.ps1 file is saved
•	.\source-Openrc.ps1 <location of openrc.rc file>\openrc.rc
Run this command
Go to run “.\nova.exe list” to check.

