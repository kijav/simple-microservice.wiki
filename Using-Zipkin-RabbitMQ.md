* Currency Converter Service - Direct Call http://localhost:8100/currency-converter/from/USD/to/INR/quantity/10
* Currency Converter Service - Feign 	http://localhost:8100/currency-converter-feign/from/EUR/to/INR/quantity/10000
* Currency Exchange Service 	                                                                                      http://localhost:8000/currency-exchange/from/EUR/to/INR
* Eureka 	http://localhost:8761/
* Zuul - Currency Exchange & Exchange Services                                                                          
http://localhost:8765/forex-service/currency-exchange/from/EUR/to/INR                                                  
http://localhost:8765/currency-conversion-service/currency-converter-feign/from/USD/to/INR/quantity/10
* Zipkin 	http://localhost:9411/zipkin/

How to use zipkin API Gateway 

1. install erlang, rabbitmq [https://www.rabbitmq.com/install-windows.html](https://www.rabbitmq.com/install-windows.html) to use rabbitmq we need erlang

2. add on application except netflix eureka naming server
```
<dependency>
	<groupId>org.springframework.cloud</groupId>
	<artifactId>spring-cloud-starter-sleuth</artifactId>
</dependency>

<dependency>
	<groupId>org.springframework.cloud</groupId>
	<artifactId>spring-cloud-sleuth-zipkin</artifactId>
</dependency>

<dependency>
	<groupId>org.springframework.cloud</groupId>
	<artifactId>spring-cloud-starter-bus-amqp</artifactId>
</dependency>

@Bean
public Sampler defaultSampler(){
	return Sampler.ALWAYS_SAMPLE;
}
```

3. install zipkin (on bash for windows) :
* curl -sSL https://zipkin.io/quickstart.sh | bash -s
* To run the server :
java -jar zipkin.jar

4. start rabbitMQ and type on bash to start zipkin on rabbitMQ
* RABBIT_URI=amqp://localhost java -jar zipkin.jar