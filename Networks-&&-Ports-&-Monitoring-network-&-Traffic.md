### CORS, what is it and how to allow frontend code to be able accessing resources cross-origin 

> Adding mode: 'no-cors' won’t magically make things work. Browsers by default block frontend code from accessing resources cross-origin. If a site sends Access-Control-Allow-Origin in its responses, then browsers will relax that blocking and allow your code to access the response.

> But if a site doesn’t send the Access-Control-Allow-Origin header in its responses, then there’s no way your frontend JavaScript code can directly access responses from that site. In particular, specifying mode: 'no-cors' won’t fix that (in fact it’ll just make things worse).
> See more info https://stackoverflow.com/questions/54896998/how-to-process-fetch-response-from-an-opaque-type

```
Here is possible solution, lets assume php backend server + reactJS frontend app
Add this into php (this is origin or site where you want to access resources)
header("Content-type: application/json; charset=UTF-8");
header('Access-Control-Allow-Origin: *');
```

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