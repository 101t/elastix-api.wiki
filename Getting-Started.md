# Elastix API
Welcome to elastix-api repository, it is API provider will be included inside Elastix Server, it is written in **PHP4 no dependency required** because it is based on elastix available dependency, some external libraries included such as json_encode and parse_ini because php4 version didn't provide it, this project cover some important functions of Elastix to build your own CRM system, or to take control on your PBX using external dashboard, it may also to control many PBX system you have installed on your Data Center, and more.

This contains two main classes:
1. Asterisk (Telephony Framework).
2. Elastix (FreePBX, Web Control Panel of Asterisk).

# Download and Installation:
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
# Base URL:
Project URL will be located in server side under folder `/var/www/html` beside elastix php project, the base url will be based on your IP server + `/api/api.php`, remember that Elastix web project has self signed ssl certificate this may cause verification error in your implementation code.
```
https://<your_server_ip>:443/api/api.php
```

# Tutorial Implementations:
In this api tutorial we are using request **GET/POST/HEAD** methods to manipulate with Asterisk/Elastix using many methods `elastix nd asterisk commands`, also we connect with mysql database to make some modification, mostly we receive json response as data content type. 

[Let's generate](https://www.lastpass.com/password-generator) any 50 random chars and numbers for key to be used in `Authorization` this will be passed in HTTP Header as key token to be authorized to connect to this api, in this case let's be `kJBJzUqZ2W9THvW9vrFTEzXN7NNfDv9XyzENAn7teWDsZCcYHj`, then HTTP Header will be like:

```
POST /api/api.php HTTP/1.1
Content-Type: application/x-www-form-urlencoded
Authorization: kJBJzUqZ2W9THvW9vrFTEzXN7NNfDv9XyzENAn7teWDsZCcYHj
```
This project covers important functions:

* Get Authentication
* Get SIP Peers
* Get SIP Extensions
* Check System Resources
* Get CDR Report
* Get *.wav files
* Get Hard Driver State
* Check IPTable Status
* Get Active Call (Live Calls)
* SIP Trunk / Extension Management (Create, Read, Update, Delete)
* Follow Me Extension Management (Create, Read, Update, Delete)


## Get Authentication:
**HTTP Method:** POST<br>
**Authorization Head:** required<br>
**URL:** https://<your_server_ip>:443/api/api.php?cmd=auth<br>
**Content-Type:** application/x-www-form-urlencoded<br>
**Response:** application/json
```json
{
    "lordword": "YWRtaW46MTIzNDU2"
}
```
This response is username & password encoded as base64 after decode will get username:password of Elastix Server in this case is 'admin:123456'.

## Get SIP Peers:
**HTTP Method:** POST<br>
**Authorization Head:** required<br>
**URL:** https://<your_server_ip>:443/api/api.php?cmd=sippeers<br>
**Content-Type:** application/x-www-form-urlencoded<br>
**Response:** application/json

The response will contain all status information about extensions and siptrunk of PBX, this function is useful to check if online/offline for internal IP Phone devices.

## Get SIP Extensions
**HTTP Method:** POST<br>
**Authorization Head:** required<br>
**URL:** https://<your_server_ip>:443/api/api.php?cmd=sipextensions<br>
**Content-Type:** application/x-www-form-urlencoded<br>
**Response:** application/json

The response will contain SIP Extensions profile informations including users name username and password for every connected device in PBX, it is useful to check profile info.

## Check System Resources
**HTTP Method:** POST<br>
**Authorization Head:** required<br>
**URL:** https://<your_server_ip>:443/api/api.php?cmd=systemresources<br>
**Content-Type:** application/x-www-form-urlencoded<br>
**Response:** application/json

Actually it is not related to PBX but it is related to check system live
```json
{"datetime":"11:55:42 up  3:25","users":"5","usage":"0.19, 0.19, 0.25"}
```

## Get CDR Report
**HTTP Method:** POST<br>
**Authorization Head:** required<br>
**URL:** https://<your_server_ip>:443/api/api.php?cmd=cdrreport<br>
**Content-Type:** application/x-www-form-urlencoded<br>
**Response:** application/json

I think it is the most important part of this repo is CDR report to get all call history that stored in MySQL in Asterisk database including the internal and external calls, and also call state (ALL, ANSWERED, BUSY, FAILED, NO ANSWER)
When implement this function no parameter is required but this query may could be customized with short filter parameters to get CDR report by range date or by call state, the request parameters:
```
startdate 	: 	2017-12-05 00:00:00
enddate 	: 	2017-12-07 23:59:59
fieldname 	: 	src, dst, channel, dstchannel, accountcode
fieldpattern    : 	<any>
status 		: 	ALL, ANSWERED, BUSY, FAILED, NO ANSWER
limit 		: 	100 <integer>
recordings 	: 	all, only, without
```

## Get *.wav files
**HTTP Method:** POST<br>
**Authorization Head:** required<br>
**URL:** https://<your_server_ip>:443/api/api.php?cmd=getwavfile&name=THE_FILE_NAME<br>
**Content-Type:** application/x-www-form-urlencoded<br>
**Response:** application/octet-stream

This function let you download wave file from PBX central to listen to your client, this is helpful for helpdesk services and let you learn more about customer what customer needs from help desk to give good and useful information ... etc. in this case this requred two paramter based on CDR Report json response that include two important fields **wavname** and **calldate** this two fields will combinate it in one param called **name** example:

```
wavname      : "out-05355620760-101-20151208-102449-1449563089.106.wav"
calldate     : "2015/12/08"
```
The `name` will be like that:
```
name         : "/2015/12/08/out-05355620760-101-20151208-102449-1449563089.106.wav"
```
name parameter represents filename director that stored in Elastix Central under main director `/var/spool/asterisk/monitor`, The response if file found as:
```
Content-Disposition: attachment; filename=out-05355620760-101-20151208-102449-1449563089.106.wav
Content-Length: 4029223
Content-Type: application/octet-stream;
```
If file does not exists the response will be json as
```
HTTP/1.0 404 Not Found
Content-Type: application/json

{"status": "File not found", "code": 404}

```