## Installation (1.1.6)

 * [googledrive (v3)](https://github.com/umjammer/vavi-apps-fuse/wiki#-googledrive-v3)
 * [onedrive (v1)](https://github.com/umjammer/vavi-apps-fuse/wiki#-onedrive-v1)
 * [onedrive (graph)](https://github.com/umjammer/vavi-apps-fuse/wiki#-onedrive-graph)

### ![googledrive](https://img.icons8.com/color/24/000000/google-drive.png) googledrive (v3)

#### Application Credential

https://console.developers.google.com/

download from [[credentials >> your_id >> download json]](https://console.developers.google.com/) 
 and locate it into `${HOME}/.vavifuse/googledrive.json`

#### Property Files

 1. application credential

```shell
$ cat ${HOME}/.vavifuse/google.properties
google.googledrive.applicationName=vavi-apps-fuse
google.googledrive.scopes=https://www.googleapis.com/auth/drive
google.googledrive.accessType=offline
```

 2. user credential (if you use `vavi.net.auth.oauth2.google.GoogleLocalAuthenticator`)

```shell
$ cat ${HOME}/.vavifuse/credentials.properties
google.password.xxx@yyy.zzz=your_password
google.totpSecret.xxx@yyy.zzz=your_totp_secret
```

### ![onedrive](https://img.icons8.com/color/24/000000/skydrive.png) onedrive (v1)

#### Application Credential

https://github.com/umjammer/OneDriveJavaSDK#registration

#### Property Files

 1. application credential

```shell
$ cat ${HOME}/.vavifuse/onedrive.properties
onedrive.applicationName=your_application_name
onedrive.clientId=your_client_id
onedrive.clientSecret=your_client_swcret
onedrive.redirectUrl=http://localhost:30000
onedrive.scopes=onedrive.readwrite
```

 2. user credential (if you use `vavi.net.auth.oauth2.microsoft.MicrosoftLocalAuthenticator`)

```shell
$ cat ${HOME}/.vavifuse/credentials.properties
microsoft.password.xxx@yyy.zzz=your_password
microsoft.totpSecret.xxx@yyy.zzz=your_totp_secret
```

### ![onedrive](https://img.icons8.com/color/24/000000/skydrive.png) onedrive (graph)

#### Application Credential

https://portal.azure.com/#blade/Microsoft_AAD_RegisteredApps/ApplicationsListBlade

#### Property Files

 1. application credential

```shell
$ cat ${HOME}/.vavifuse/onedrive.properties
microsoft.graph.applicationName=your_application_name
microsoft.graph.clientId=your_client_id
microsoft.graph.clientSecret=your_client_swcret
microsoft.graph.redirectUrl=http://localhost:30000
microsoft.graph.scopes=files.readwrite.all,offline_access,user.read
```

 2. user credential (if you use `vavi.net.auth.oauth2.microsoft.MicrosoftLocalAuthenticator`)

```shell
$ cat ${HOME}/.vavifuse/credentials.properties
microsoft.password.xxx@yyy.zzz=your_password
microsoft.totpSecret.xxx@yyy.zzz=your_totp_secret
```


----
<sub>
 <a href="https://icons8.com/icon/13630/google-ドライブ">Google Drive</a> / 
 <a href="https://icons8.com/icon/13638/onedrive">OneDrive icon by Icons8</a>
</sub>
