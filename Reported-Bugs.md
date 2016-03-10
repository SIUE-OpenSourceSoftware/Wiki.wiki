### HTML Form Bug related to Date Picking

https://issues.openmrs.org/browse/HTML-621
> The year selected in the datepicker calendar is only set when a day or month is selected. This will cause issues when you accidentally select the wrong year, you have to re-select the day and month too. 


Probably in this repo: https://github.com/openmrs/openmrs-module-htmlformentry 
requires knowledge on Java Server Page format.

>In htmlFormEntry.js there is a reference to a 'hack' on line 326 which calls a function on line 550 that is not quite finished. Perhaps that is the culprit. 


>UPDATE: The bug will most likely be closed as the issue is upstream in the JQuery library. 

Bug Closed