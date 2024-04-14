### Tools
- app.diagrams.net

### Real example for micro service architecture, used tools, frameworks, etc.
![image](https://github.com/lukes8/wiki-notes/assets/31177897/33c1f5f6-91c8-449a-82a6-5e4a36daf8b9)

### API Gateway, Spring Cloud
```
gatekeeper that keep cloud architecture components in secure way
What we can maintain with this?
- routing which means allowing us to use only one IP address to access to different resources (eureka server, micro services, etc.)
- with routes we are able to allow what kind of services or REST API can be reached behind the API Gateway (lets imagine it like kind of proxy)
- auth mechanism on gatekeeper securing all flows coming to our cloud architecture
- load balancing LB means when having more instances of some service and we want having ability how to transparently access it without interruption.
it will use free one instance that has less traffic or is with no troubles
- as far as the services have high load we can balance or spread this load using LB pattern
```

### Eureka,  Discovery server to client pattern
```
discovery server DS allows us maintain and manage more micro services to communicate between themself without more effort
in real example, we can have one DS and more client as consumers that are registered to one instance of DS. 
They can fetch information from DS registry to check with what micro services they can communicate. So this bring us good option how to keep this registry info with list of services for smooth communication.
we can even define Load balancing from client if we expect other service have multiple instances. If we dont provide it then WebClient cannot reach other service as it expects one service.

```

### Flow diagram for Eureka Discovery to Client architecture 
![image](https://github.com/lukes8/wiki-notes/assets/31177897/91abc2df-fb44-423e-af33-357b4c1178f3)

### Flow diagram for Discovery server to client pattern 
![image](https://github.com/lukes8/wiki-notes/assets/31177897/9c0b8273-5b17-469b-9412-da280e8cb0d9)

### Flow diagram with registry
![image](https://github.com/lukes8/wiki-notes/assets/31177897/f5dac802-5d0e-49c6-ae3f-1e4e66aba6ae)

### KeyCloak, Realm, Auth service, Spring WebFlux instead of MVC, 
```

```