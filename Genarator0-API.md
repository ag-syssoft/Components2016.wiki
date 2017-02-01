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