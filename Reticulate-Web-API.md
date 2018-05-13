# Reticulate Web API
In order to facilitate easier development of Reticulate based applications, a web server is included as part of the reticulate peer. Currently, this is very simple and only supports the fetch operation, however, in the future, it is planned to contain API endpoints for all of the major network functions.

This is intended to allow the development of an App Store system that runs on the reticulate network.

The planned API is detailed below:

## API

### File Operations

To fetch a file:

`GET file/<fileId>`

To register a file with the network:

`POST file?fileId=<fileId>&name=<name>`

The post body should contain the contents of the file.

To remove a file from the network:

`DELETE file/<fileId>`

### Sharing Files

To share a file with another user:

`POST file/<fileId>/share?userAddress=<userAddress>&userKey=<userKey>&accessLevel=<accessLevel>`

To revoke a user's share:

`DELETE file/<fileId>/share/<userAddress>`

To get a user's access level:

`GET file/<fileId>/share/<userAddress>`

To update a user's access level:

`PUT file/<fileId>/share/<userAddress>?accessLevel=<accessLevel>`

### Web App Operations

Web apps will be served from their own directory in the apps folder. The files in a web apps folder will be accessed statically. e.g. A password manager app may use the path: `apps/PasswordManager`