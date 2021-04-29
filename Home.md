## Authorize / 授权
### Login via the following URL (right click to open a new tab) / 通过下面URL登录 (右键新标签打开)
#### Business, Personal (Home) versions / 国际版, 个人版(家庭版)
[https://login.microsoftonline.com/common/oauth2/v2.0/authorize?client_id=ad5e65fd-856d-4356-aefc-537a9700c137&response_type=code&redirect_uri=http://localhost/onedrive-login&response_mode=query&scope=offline_access%20User.Read%20Files.ReadWrite.All](https://login.microsoftonline.com/common/oauth2/v2.0/authorize?client_id=ad5e65fd-856d-4356-aefc-537a9700c137&response_type=code&redirect_uri=http://localhost/onedrive-login&response_mode=query&scope=offline_access%20User.Read%20Files.ReadWrite.All)

#### 21vianet (CN) version / 世纪互联
[https://login.chinacloudapi.cn/common/oauth2/v2.0/authorize?client_id=4fbf37cf-dc83-4b60-b6c1-6230546e247b&response_type=code&redirect_uri=http://localhost/onedrive-login&response_mode=query&scope=offline_access%20User.Read%20Files.ReadWrite.All](https://login.chinacloudapi.cn/common/oauth2/v2.0/authorize?client_id=4fbf37cf-dc83-4b60-b6c1-6230546e247b&response_type=code&redirect_uri=http://localhost/onedrive-login&response_mode=query&scope=offline_access%20User.Read%20Files.ReadWrite.All)


#### Google Drive
Enter command `LightUploader -v 3` to get, after that, the obtained `authorization code` is authorized in the form of `LightUploader -v 3 -a "authorization code"`

输入 `LightUploader -v 3` 获取授权链接，之后将获取到的`授权码`以 `LightUploader -v 3 -a "authorization code"` 方式授权