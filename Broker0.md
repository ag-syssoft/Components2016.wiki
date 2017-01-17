CamelRabbitCISHARP

Broker erreichbar aus dem Uni-Netz über 

"rabbitmq://81.169.242.49/out?username=kompo&password=kompo&queue=out&skipQueueDeclare=true"

Um Camel mit maven zu kompilieren wird folgende Lib benötigt:
 
    <dependency>
    	<groupId>org.apache.camel</groupId>
    	<artifactId>camel-rabbitmq</artifactId>
    	<version>2.18.1</version>
    </dependency>

Ping/Pong ist noch nicht implementiert. (Stand 17.01)