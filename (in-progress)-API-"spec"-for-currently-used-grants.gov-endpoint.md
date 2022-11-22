The endpoint that we call is : https://www.grants.gov/grantsws/rest/opportunities/search/.  See [this line of code](https://github.com/usdigitalresponse/usdr-gost/blob/020dd51fcdcd7e7e58496439406f4447970f4a42/packages/server/src/lib/grantsgov.js#L66).

This endpoint is:
* Not documented
* Possibly not formally sanctioned

JSON request is formatted as follows:  
`{`  
&nbsp;&nbsp;`"startRecordNum": 0,`  
&nbsp;&nbsp;`"keyword": "",`  
&nbsp;&nbsp;`"dateRange": "7",`  
&nbsp;&nbsp;`"eligibilities": "11|20|12|13|21|22|23|02|01|05|04|06|00|25|99|07|08",`  
&nbsp;&nbsp;`"oppNum": "",`  
&nbsp;&nbsp;`"cfda": "",  `  
&nbsp;&nbsp;`"oppStatuses": "posted|forecasted",`  
&nbsp;&nbsp;`"sortBy": "openDate|desc"`  
`}  `  

The `dateRange` does have an effect. Increasing it increases the number of grants that are returned.

Changing the keywords and eligibilities (visible in the UI) don't seem to have any effect. Getting 90 days of grants with no keywords created and all eligibility codes checked returned 1826 grants. Creating a 'fubar' keyword (which hid all grants in "Browse Grants") and unchecking all Eligibility Codes returnede 1830 (this was a couple hours later, so I'm guessing that 4 grants were added during that time).

It's unclear what the `startRecordNum` indicates. Queries at different 'start points' return varying numbers of queries, so it's not like getting succeeding 'pages' of a query result:  
`gost-app  | 2022-11-22T22:34:35.499129141Z   "startRecordNum": 90,  `  
`...  `  
`gost-app  | 2022-11-22T22:34:44.912763353Z found 7 total results on grants.gov  `  
`...  `  
`gost-app  | 2022-11-22T22:34:11.967196463Z searching for  @ 80  `  
`...  `  
`gost-app  | 2022-11-22T22:34:34.286682316Z found 17 total results on grants.gov  `   

