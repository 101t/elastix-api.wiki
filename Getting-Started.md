# Elastix API
Welocme to elastix-api repository, this project cover some important functions of Elastix to build your own CRM system, or to take control on your PBX using external dashboard, it may also to control many PBX system you have installed on your Data Center, and more.

This contains two main classes:
1. Asterisk (Telephony Framework).
2. Elastix (FreePBX, Web Control Panel of Asterisk).

### Download and Installation:
To download and install this repository in your Elastix server you need to `connect as ssh` then go to folder `/var/www/html`, then you can write:
```shell
root@elastix# git clone https://github.com/tarek-aec/elastix-api.git
```
After download you need to rename folder:
```
root@elastix# mv elastix-api/ api/
```
Go to inside renamed folder `api/` and open `api.php` to set token key:
```shell
root@elastix# nano /var/www/html/api/api.php
```
Inside file replace any 50 chars key generated in `$key = "YOUR_SECRETKEY_50_RANDOM_CHARS";`:
```php
<?php 
include dirname(__FILE__)."/main/asterisk.php";
include dirname(__FILE__)."/main/elastix.php";
include dirname(__FILE__)."/main/config.php";
class APICommand
{
	public function __construct($rkey, $cmd)
	{
		$this->key = 'YOUR_SECRETKEY_50_RANDOM_CHARS';
		$this->rkey = $rkey;
		$this->cmd = $cmd;
	}

...

}
```
### Base URL:
Project URL will be located in server side under folder `/var/www/html` beside elastix php project, the base url will be based on your IP server + `/api/api.php`, remember that Elastix web project has self signed ssl certificate this may cause verification error in your implementation code.
```
https://<your_server_ip>:443/api/api.php
```

### Tutorial Implementations:
In this api tutorial we are using request **GET/POST/HEAD** methods to manipulate with Asterisk/Elastix using many methods `elastix nd asterisk commands`, also we connect with mysql database to make some modification, mostly we receive json response as data content type. 

[Let's generate](https://www.lastpass.com/password-generator) any 50 random chars and numbers for key to be used in `Authorization` this will be passed in HTTP Header as key token to be authorized to connect to this api, in this case let's be `kJBJzUqZ2W9THvW9vrFTEzXN7NNfDv9XyzENAn7teWDsZCcYHj`, then HTTP Header will be like:

```
POST /api/api.php HTTP/1.1
Content-Type: application/x-www-form-urlencoded
Authorization: kJBJzUqZ2W9THvW9vrFTEzXN7NNfDv9XyzENAn7teWDsZCcYHj
```
