# Assignment brief

1. Build a software system based on different types of services (grade S).
   - Web server exposing secured REST services, and using internally (> 2) microservices
     - expose a secured REST api - 1p
     - scalability
       - use load balancers (e.g. nginx), or use scalable web-sockets (e.g. Redis) - 1p
     - communication
       - use message brokers (e.g. RabbitMQ) - 1p
       - use event streaming (e.g. Kafka) - 1p
       - use a FaaS - 1p
   - Web app consuming the REST services and receiving server side notifications - 1p.
     - use micro frontend architecture - 1p
   - Containers used to deploy the solution (e.g. docker, kubernetes) - 1p
   - Documentation:
     - UML, c4 models describing the system - 1p
