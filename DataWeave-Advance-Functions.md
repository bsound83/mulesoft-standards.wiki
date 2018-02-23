# Advance Dataweave Functions

A list of Dataweave functions that are useful in an assortment of scenarios.

<details>
<summary><strong>Add year(s) to a date with dynamic period</strong></summary>

```
// basic - adding 1 year
%function getDateStaticAdd(d)        
	d + |P1Y|

// year
%function getDatePlusYear(d,y)        
	d + (("P" ++ (y as :number default 0) ++ "Y") as :period)

// month
%function getDatePlusMonth(d,m)        
	d + (("P" ++ (m as :number default 0) ++ "M") as :period)

// day

%function getDatePlusDay(d,dd)        
	d + (("P" ++ (dd as :number default 0) ++ "D") as :period)
```
</details>

<details>
<summary><strong>Splitting a string except enclosed within a single quote</strong></summary>

```
%dw 1.0
%output application/dw

%var str = "The phrase is 'The quick brown fox jumps over the lazy dog'"
%var splString = str splitBy /\s+(?=(?:[^\']*\'[^\']*\')*[^\']*$)/

---
splString

RESULT: 
[
  "The",
  "phrase",
  "is",
  "'The quick brown fox jumps over the lazy dog'"
]

```
</details>
