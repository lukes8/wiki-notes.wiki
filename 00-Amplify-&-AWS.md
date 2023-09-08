### AWS amplify deployment url
You can check status of deployment or pull your app to your local (dont forget to push your changes on github to be in sync)
```
https://eu-north-1.console.aws.amazon.com/amplify/home?region=eu-north-1#/<APP_ID>
```

### Amplify deployment and hosted apps, difference between staging and main app, amplify UI 
```
In first wave you create staging app on your local
This app is not supposed to be deployed on AWS hosting, it is only localhost
https://staging.<APP_ID>.amplifyapp.com/
amplify pull --appId <APP_ID> --envName staging
https://eu-north-1.admin.amplifyapp.com/admin/<APP_ID>/main/data-manager

Finally you can deploy your app to next environment (main)
The APP_ID will be different and region maybe as well
https://main.<APP_ID>.amplifyapp.com/
amplify pull --appId <APP_ID> --envName main
https://us-east-1.admin.amplifyapp.com/admin/<APP_ID>/main/data-manager

```
Main takeaways
> both env (staging, main) has custom databases
> you cannot transfer database from stage to main (probably)
> you can pull any of app from env, but better is keep proper order (staging on localhost, then deploy)
> use US-EAST-1

### AWS billing, list of services, route 53
```
https://us-east-1.console.aws.amazon.com/billing/home?region=us-east-1#/bills

https://us-east-1.console.aws.amazon.com/route53/v2/home#Dashboard
```

### AWS APIs, change API KEY, expiration
```
https://us-east-1.console.aws.amazon.com/appsync/home?region=us-east-1#/apis

There in amplify app is file aws-exports.js in the root
Here you can set new API KEY if needed (for proper region)
Tip: you can change expiration date for at least one year

```

### AWS hosted regions
```
there are different hosted zones where we can deploy apps ie.
just visit this url and click on right combobox to select specific region machine
for example us-east-1 or eu-north-1
https://us-east-1.console.aws.amazon.com/appsync/home?region=us-east-1#/apis


```