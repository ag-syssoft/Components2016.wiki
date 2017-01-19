CamelRabbitCISHARP

Broker erreichbar aus dem Uni-Netz über 

"rabbitmq://136.199.51.111/out?username=kompo&password=kompo&queue=inExchange&skipQueueDeclare=true"

Um Camel mit maven zu kompilieren wird folgende Lib benötigt:
 
    <dependency>
    	<groupId>org.apache.camel</groupId>
    	<artifactId>camel-rabbitmq</artifactId>
    	<version>2.18.1</version>
    </dependency>

Ping/Pong ist noch nicht implementiert. (Stand 17.01)