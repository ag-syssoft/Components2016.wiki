# ZMQ
Die Übertragung per ZMQ erfordert Freigabe von Port 5554 auf Brokerseite.
Für den Kontakt per zmq sind folgende Dependencies erforderlich:
```
<dependency>
	<groupId>org.zeromq</groupId>
	<artifactId>jeromq</artifactId>
	<version>0.3.6</version>
</dependency>

<dependency>
	<groupId>org.apache-extras.camel-extra</groupId>
	<artifactId>camel-zeromq</artifactId>
	<version>2.15.0</version>
</dependency>
```

Die JARs (akka und typsafe/config) werden von Maven aufgrund der camel-zeromq dependency automatisch hinzugefügt. Die heruntergeladenen JARs (ZIPs) waren bei uns fehlerhaft (getestet mit 7zip), wesshalb der Build nicht funktionierte.
In diesem Fall stehen die Bibliotheken hier zum Download bereit:
[LKoll.de/sudokuJARs](http://lkoll.de/sudokuJARs)


# REST
Der Generator bietet einen RESTful Service unter dem Pfad `/api/` an. 

Folgende Dependency ist erforderlich:
```
<dependency>
	<groupId>org.apache.camel</groupId>
	<artifactId>camel-restlet</artifactId>
	<version>2.18.1</version>
</dependency>
```

Der Enpoint `message` erwatet per POST ein JSON Objekt wie in der Übung besprochen:
```
{
	"request-id":"xyz",
	"sender":"gui",
	"instruction":"generate:1",
	"sudoku":"0,0,0,0,0,0,0,0,0,
			  0,0,0,0,0,0,0,0,0,
			  0,0,0,0,0,0,0,0,0,
			  0,0,0,0,0,0,0,0,0,
			  0,0,0,0,0,0,0,0,0,
			  0,0,0,0,0,0,0,0,0,
			  0,0,0,0,0,0,0,0,0,
			  0,0,0,0,0,0,0,0,0,
			  0,0,0,0,0,0,0,0,0"
}
```