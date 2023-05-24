API docs:

https://global.download.synology.com/download/Document/Software/DeveloperGuide/Package/FileStation/All/enu/Synology_File_Station_API_Guide.pdf

Get API version:
``` bash
https://<nas id>.quickconnect.to/webapi/query.cgi?api=SYNO.API.Info&version=1&method=query&query=SYNO.API.Auth,SYNO.API.Info
```



Get all APIs apparently
``` bash
https://<nas id>.quickconnect.to/webapi/query.cgi?api=SYNO.API.Info&version=1&method=query&query=all
```


Login request:

``` bash
https://<nas id>.quickconnect.to/webapi/query.cgi?api=SYNO.API.Auth&version=3&method=login&account=<username>&passwd=<password>&session=FileStation&format=cookie
```



from curl:

``` bash
curl -k 'https://<nas id>.quickconnect.to/webapi/query.cgi?api=SYNO.API.Auth&version=3&method=login&account=<username>&passwd=<password>&session=FileStation&format=cookie' -H 'user-agent: Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/113.0.0.0 Safari/537.36' -H 'authority: <nas id>.quickconnect.to' -H 'referer: <nas id>.quickconnect.to'
```


to retrieve session ID:

``` bash
<above command> | jq ‘.data.sid’
```

