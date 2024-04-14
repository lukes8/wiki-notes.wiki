### API Gateway, Spring Cloud
```
gatekeeper that keep cloud architecture components in secure way
What we can maintain with this?
- routing which means allowing us to use only one IP address to access to different resources (eureka server, micro services, etc.)
- auth mechanism on gatekeeper securing all flows coming to our cloud architecture
- load balancing LB means when having more instances of some service and we want having ability how to transparently access it without interruption.
it will use free one instance that has less traffic or is with no troubles
- as far as the services have high load we can balance or spread this load using LB pattern
```