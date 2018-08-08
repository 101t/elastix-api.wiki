# Elastix API
Welocme to elastix-api repository, this project cover some important functions of Elastix to build your own CRM system, or to take control on your PBX using external dashboard, it may also to control many PBX system you have installed on your Data Center, and more.

### Project contains two main classes:
1. Asterisk (Telephony Framework).
2. Elastix (FreePBX, Web Control Panel of Asterisk).

### Tutorial Implementations:
In this api tutorial we are using **GET/POST/HEAD** methods to manipulate with Asterisk/Elastix using many methods `elastix nd asterisk commands` and also we connect with mysql database to make some modification.
[Let's generate](https://www.lastpass.com/password-generator) any 50 random chars and numbers for key to be used in `Authorization` this will be passed in HTTP Header as key token to be authorized to connect to this api, in this case let's be `kJBJzUqZ2W9THvW9vrFTEzXN7NNfDv9XyzENAn7teWDsZCcYHj`, then HTTP Header will be like:

```
POST /api/api.php HTTP/1.1
Content-Type: application/x-www-form-urlencoded
Authorization: kJBJzUqZ2W9THvW9vrFTEzXN7NNfDv9XyzENAn7teWDsZCcYHj
```
