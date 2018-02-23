# Advance Dataweave Information

Sometimes you hit a limitation with DataWeave and you need to add complex logic with your transformation. There are 2 primary ways to implement complex functionality.

1. global functions
1. dataweave lookup function

## Global Functions
### USE CASES
<details>
  <summary>Need to obtain the last day of month - NO NATIVE FUNCTION EXISTS</summary>

**Create a java class - EXAMPLE: DateUtility**
```
package com.mspairport.mule.util;

import java.text.ParseException;
import java.text.SimpleDateFormat;
import java.util.Calendar;
import java.util.Date;

public class DateUtility {

  public Date getLastDayOfMonth(String date, String dateFormat) throws ParseException {
		
    SimpleDateFormat simpleDateF = new SimpleDateFormat(dateFormat);
    Date convertedDate = simpleDateF.parse(date);
    Calendar c = Calendar.getInstance();
    c.setTime(convertedDate);
    c.set(Calendar.DAY_OF_MONTH, c.getActualMaximum(Calendar.DAY_OF_MONTH));
    return c.getTime();		
  }
	
}

```
**Add Global Function inside configuration file - preferably inside global.xml**
```
<configuration doc:name="Configuration">
  <expression-language autoResolveVariables="true">
    <import class="com.mspairport.mule.util.DateUtility"/>
    <import class="com.mspairport.mule.util.FilterUtility"/>
    <global-functions>            
      def getLastDayMonth(date){
        return new com.mspairport.mule.util.DateUtility().getLastDayOfMonth(date,"yyyy-MM-dd'T'HH:mm:ss");
      }				
    </global-functions>
  </expression-language>
</configuration>
```
**Call global function inside DataWeave**
```
%dw 1.0
%output application/json

%var testDate = |2017-15-01|
---

{
  lastDayOfMonth: getLastDayMonth(testDate)
}
```

**Result**
```
{
  lastDayOfMonth: "2017-31-01"
}
```
</details>
<details>
  <summary>Need to filter object field within an array with an array of strings.</summary>
EXAMPLE:

```
// array

[
  {
    "color": "blue",
    "size": "25px"
  },
  {
    "color": "red",
    "size": "30px"
  },
  {
    "color": "yellow",
    "size": "50px"
  }
]

// list of array to filterr

["red","yellow"]

// we want to return the array of objects with the following result:

[
  {
    "color": "red",
    "size": "30px"
  },
  {
    "color": "yellow",
    "size": "50px"
  }
]

```
We add the string array as a property in the properties file as comma delimited value:
```
// inside app.properties file
listArrayOfString='red','yellow'

// within implementation file
// convert string into ArrayList within MuleSoft
<set-variable variableName="arrayListToFilter" value="#[Arrays.asList(${listArrayOfString})]" doc:name="Set Variable for Array of strings to filter"/>
```
We can create a Java Class to process the logic and create a global function as the public interface.

**JAVA Class - EXAMPLE: FilterUtility**
```
package com.mspairport.mule.util;

import java.util.*;

public class FilterUtility {

	// need to create method to filter an arraylist of objects with an arraylist of strings
	public Boolean compareListObjToListString(LinkedHashMap obj, String fieldName, ArrayList<String> strList) {
		
		// get our valueToCompare
		String strToCompare = (String) obj.get(fieldName);
		
		// iterate over our 
		for (String strCompare : strList) {
			System.out.println("comparing " + strCompare + "with " + strToCompare);
			if(strCompare.equals(strToCompare)) {
				return true;
			}
			
		}
		
		return false;
	}
	
}

```
**Global Function**<br/>
**inside mule_config.xml file**
```
<configuration doc:name="Configuration">
	<expression-language autoResolveVariables="true">
		<import class="com.mspairport.mule.util.FilterUtility"/>
		<global-functions>            			
			def filterCourses(coursesToCompare, coursesAccepted) {
				return new com.mspairport.mule.util.FilterUtility().compareListObjToListString(coursesToCompare, "Id", coursesAccepted );
			}
		</global-functions>
	</expression-language>
</configuration>
```
**Implement inside DataWeave**<br/>
**<span style="color: red;">NOTE: We need to add the array to compare our payload as a comma separated list as a property</span>**
```
%dw 1.0
%output application/json
---
payload filter (filterCourses($,flowVars.arrayListToFilter))
```
</details>

## DataWeave Lookup Function
### USE CASES
**Call a custom Java POJO from Dataweave using a lookup function**

**Dataweave lookup example**
```
data: lookup( "lookupFlow", payload )
```

**MuleSoft Configuration XML example**
```
<spring:beans>
    <spring:bean id="pojoUtil" name="pojoUtil" class="com.mspairport.mule.utils.PojoUtil"/>
</spring:beans>

<flow name="lookupFlow">
    <component doc:name="Java">
        <spring-object bean="pojoUtil"/>
    </component>
</flow>
```
**Java POJO example**
```
package com.mspairport.mule.utils;

import org.mule.api.MuleEventContext;
import org.mule.api.MuleMessage;
import org.mule.api.lifecycle.Callable;

public class PojoUtil implements Callable {

	@Override
	public Object onCall(MuleEventContext eventContext) throws Exception {

		MuleMessage muleMessage = eventContext.getMessage();
		
		// Note: Cast the payload to appropriate object
		Oject payload = muleMessage.getPayload();

		// Add logic to transform payload as needed
		
		return payload;
	}
}
```