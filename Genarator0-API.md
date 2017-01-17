Der Generator bietet einen RESTful Service unter dem Pfad `/api/` an. 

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