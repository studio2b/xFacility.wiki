xFTool is the fastest way to make a back-end of HTML5 Apps. AJAX communication in JSON is easy with xFTool. Especially xFTool is the best way to design REST API style App. There is no need to make a API server to deliver APIs for 3rd Party.

#XFTool
XFTool is the main class to make a app.

##REST API

If Apache is running on your server, below REST URI will be supported.
(The wizard of .htaccess will be included.)

//example.com/toolInstanceName/methodName/
//example.com/toolInstanceName/methodName/dataIndexNo

//example.com/toolInstanceName/instanceVariable/methodName/
//example.com/toolInstanceName/instanceVariable/methodName/dataIndexNo

/dataIndexNo is optional

For example...

//example.com/mail/send/

//example.com/mail/read/123

##HTTP Header
HTTP Headers are important when request is sent to xFTool. It defines how to process data which is sent.

###Authorization
OAuth2.0 Token

###Return-type
xFacility detects what type data returns in by 'Accept' or 'X_Requested_With' in header of a request.
If 'Accept: application/json' or 'X_Requested_With: XMLHttpRequest' is included in HTTP header, xFacility returns data in JSON. Others are regarded as reqesting a HTML return.

##Methods

CURD|HTTP Request|xFacility|SQL
----|------------|---------|---
READ|GET|BROWSE(PERUSE)|SELECT
CREATE|POST|CREATE|INSERT
UPDATE|PUT|UPDATE|UPDATE
DELETE|DELETE|DELETE|DELETE

Basically methods are four of kinds – Create, Update, Read and Delete.
In REST API, CURD are matched with four of HTTP Requests.
And each HTTP request call a method of a tool of xFacility(We call it XFTool.) automatically.
The above table is a summary of methods.

###POST
POST method is using to write data or create something new.

###GET
GET method is using to read data.

###PUT
PUT method is using to update data.

###DELETE
DELETE method is using to delete data.

#XFModel

#XFView

#XFController