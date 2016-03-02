#xFTool
xFTool is the fastest way to make a back-end of HTML5 Apps. AJAX communication in JSON is easy with xFTool. Especially xFTool is the best way to design REST API style App. There is no need to make a API server to deliver APIs for 3rd Party.

##HTTP Header
HTTP Headers are important when request is sent to xFTool. It defines how to process data which is sent.

###Authorization
OAuth2.0 Token

###Return-type
xFacility detects what type data returns in by 'Accept' or 'X_Requested_With' in header of a request.
If 'Accept: application/json' or 'X_Requested_With: XMLHttpRequest' is included in HTTP header, xFacility returns data in JSON. Others are regarded as reqesting a HTML return.

##Methods

###POST
POST method is using to write data or create something new.

###GET
GET method is using to read data.

###PUT
PUT method is using to update data.

###DELETE
DELETE method is using to delete data.