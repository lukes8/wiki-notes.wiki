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
```


### How to detect used addresses/ports with PID, how to kill unused ports/processes

```
netstat -ano

taskkill /f /pid <process_id>
```