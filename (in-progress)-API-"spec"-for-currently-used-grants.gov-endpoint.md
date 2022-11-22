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

but the keywords and eligibilities don't seem to have any effect.

It's unclear what the 'start point' number indicates, as queries at different 'start points' return varying numbers of queries, e.g.,
