#HTTP Header

##Return Type
xFacility detects what type data returns in by 'Accept' or 'X_Requested_With' in header of a request.
If 'Accept: application/json' or 'X_Requested_With: XMLHttpRequest' is included in HTTP header, xFacility returns data in JSON. Others are regarded as reqesting a HTML return.