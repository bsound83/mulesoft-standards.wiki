These standards are for using Dataweave, MuleSoft's tranform message component. Dataweave enable data transformation through its propriety syntax. The syntax is similar to JSON. 

### EXAMPLE
```
%dw 1.0
%output application/xml
---
{
  order: {
    type: "Book",
    title: payload.title,
    details: "By $(payload.author) ($(payload.year))"
  }
}
```

### CONVENTION
* %output - define the output of the message
  * options: 
    * application/java - JAVA 
    * application/dw - DATAWEAVE
    * application/xml - XML
    * application/json - JSON
* <strong>---</strong> - this text separates the options from the dataweave transformation syntax
* %type - defines a custom type
  * EXAMPLE: `%type localdate = locatdatetime { format: "yyyy-MM-dd HH:mm:ss" }`
* %var - defines a variable
  * EXAMPLE: `%var filtered-payload = payload filter ($.id == 1) `
* %function - defines a custom function
  * EXAMPLE: 
```
%function returnYesNo(input)
  true when input == "1"
  otherwise false
```
* logical comparison - Dataweave uses somewhat of a verbose syntax when it comes to conditional statements
  * EXAMPLE:
```
// check to see if number is greater than 5 return "black" else if greater than 3 return "white else return "yellow"
"black" when payload.colorId > 5 otherwise "white" when payload.colorId > 3 otherwise "yellow"
```
* <strong>payload</strong>
  * default keyword for the current payload

### Additional Resources
* [MuleSoft 3.8 DataWeave Documentation](https://docs.mulesoft.com/mule-user-guide/v/3.8/dataweave-operators)