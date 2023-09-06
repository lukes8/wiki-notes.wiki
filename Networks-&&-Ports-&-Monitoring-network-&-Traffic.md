### CORS origin
```
The CORS issue is displayed in this use case:
when you want to import file via Swagger but file is still opened in editor. The CORS prevents this to be passed because of some resources troubles or security.
Example of error message:
Failed to fetch.
Possible reasons:
- CORS
- Network Failure
- URL scheme must be http or https for CORS request

Next error message from React app and fetch function

localhost/:1 Access to fetch at 'http://localhost/php-rest-api/products?note=notes&amount=1&flavor=boruvka&user_id=veja' from origin 'http://localhost:3000' has been blocked by CORS policy: No 'Access-Control-Allow-Origin' header is present on the requested resource. If an opaque response serves your needs, set the request's mode to 'no-cors' to fetch the resource with CORS disabled.
```


### How to detect used addresses/ports with PID, how to kill unused ports/processes

```
netstat -ano

taskkill /f /pid <process_id>
```