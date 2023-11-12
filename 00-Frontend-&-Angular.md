```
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