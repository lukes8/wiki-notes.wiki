### npm package manager, commands, What means tilda or caret before package version
```
npm ls - list of local node modules installed
npm ls -g - list of global packages 

npm uses the tilde (~) and caret (^) to designate which patch and minor versions to use respectively. So if you see ~1.0.2 it means to install version 1.0.2 or the latest patch version such as 1.0.4. If you see ^1.0. 2 it means to install version 1.0. 2 or the latest minor or patch version such as 1.1.
```

```

Request method POST (typical use case is when we call http POST request then in Network we can see two request. OPTIONS and POST)
check whether the POST request is allowed to be sent

https://getbootstrap.com/docs/3.3/components/

string interpolation

<img src="{{ item.path }}">

property binding 
<img [src]="item.path">
```

### To generate component without tests and within some folder
```
ng generate component <green> --skip-tests
ng generate component items/<green> --skip-tests
```

### To generate component or whatever with no folder
```
ng g c test --flat
ng g module test --flat
ng g service test --flat
```