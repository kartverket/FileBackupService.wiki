# Welcome to the FileBackupService wiki!

## Register Windows service

When project is compiled, you have to register the binary as a service. This can be done in Powershell like this:

#Run script as admin

#Parameters for the new service, change as you like  
$serviceName ="MyFileBackupService"  
$exeFullName= "C:\Users\someone\Source\Repos\FileBackupService\bin\Release\FileBackupService.exe"  
$serviceDisplayName="FileBackupService"  
$serviceDescription="A service for backing up these files..."  


#Create and register a new windows service  
New-Service -Name $serviceName -BinaryPathName $exeFullName -DisplayName $serviceDisplayName -StartupType Automatic -Description $serviceDescription  

#Start the service  
Get-Service -Name $serviceName | Start-Service  


#Delete the windows service  
(Get-WmiObject win32_service -Filter "name='MyFileBackupService'").delete()

## App.config  
AppSettings has to be changed for production environment. If you make changes to this file, the service has to be restared for the changes to take place.  
