For monitoring, all of the microservices - Grafana is being used. It allows to check the status of application responses, crashes, throughput, etc. as well as a health check of the machine application works on.

Gem for gathering all information from the microservices:

```
prometheus-client ~> 2.1.0
```

## Examples of charts you can easily configure in Grafana:

* **Response time and Requests rate of Auth microservice**

![auth-response-monitoring](https://user-images.githubusercontent.com/103500451/212635455-30e1dde0-d17e-4c5e-9264-6627a2b36ff0.jpeg)

* **Disk I/O status**

![system-disk-io-monitoring](https://user-images.githubusercontent.com/103500451/212635570-314a2711-d878-4829-b624-d2f3e029d450.jpeg)
