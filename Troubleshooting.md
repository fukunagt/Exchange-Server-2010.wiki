## Index

## How to Recover Exchange Server using ADSI Configuration in Active Directory
After Exchange Server crashed and you reinstall OS, you can recover Exchange Server using ADSI configuration in Active Directory. It is really nice capability!. If you type **Setup /m:RecoverServer**, Exchange roles will be installed and configuration will be recovered automatically.

See also;

https://technet.microsoft.com/en-us/library/ff805039(v=exchg.141).aspx

## PowerShell Errors
### Unable to find a default server with Active Directory Web Services running
If you get the error message **WARNING: Error initializing default drive: 'Unable to find a default server with Active Directory Web Services running.'.**, **Active Directory Web Services** is actually stopped in Active Directory server. 

See also;

http://theadminsguide.net/2012/08/30/error-initializing-default-drive-unable-to-find-a-default-server-with-active-directory-web-services-running/