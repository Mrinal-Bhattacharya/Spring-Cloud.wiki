# Welcome to the Spring-Cloud wiki!

Idea to create this repository to build a simple reservation applicatiton which use most of the basic spring cloud technologies

* Spring Boot
* Spring cloud
* Rest Repositories
* HATEOAS (Hypermedia as the Engine of Application State)
* H2 DB
* Spring config server
* Spring config client
* Spring eureka service discovery server
* Spring eureka service discovery client
* Zuul
* Stream Kafka
* Hystrix
* Hystrix Dashboard
* Zipkin Server
* Zipkin UI
* Zipkin Client
* Actuator


Repository contains reservation-services, reservation-client, config-server, eureka-config, hystrix-dashboard and zipkin-service

* reservation-services: It is our first and simple micro service.
* reservation-client: Our micro service client.
* config-server: To get configuration from github for each application.
* eureka-config: Service discovery server so project can talk to each other.
* hystrix-dashboard: Provide dashboard based on circuit breaker.
* zipkin-service: Consumes span data over HTTP and writes them to a span store.

For JMS we required to install apache kafka in our system and it need to be running.
http://kafka.apache.org/documentation.html#quickstart

For zipkin ui we need to download jar from here:
https://raw.githubusercontent.com/joshlong/sleuth-blog/master/zipkin-web/lib/zipkin-web-all.jar
To run: java -jar lib/zipkin-web-all.jar -zipkin.web.port=:9412 -zipkin.web.rootUrl=/ -zipkin.web.query.dest=localhost:9411



**Note:** Configuration of services are store in config-repo

