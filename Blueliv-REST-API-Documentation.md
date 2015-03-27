# Blueliv REST API Documentation

## Introduction

Blueliv’s API allows you to integrate Blueliv’s Cyber Threat Intelligence into your own solutions.

The use of this API will add Cyber Threat Intelligence to your existing data, addressing a comprehensive range of cyber threats including compromised URLs, domains, IPs, etc. to turn global threat data into predictive, actionable intelligence specifically for your enterprise and the unique threats it faces. Our powerful networks of specialized search engines constantly scour the web for up-to-the-minute data and delivers real-time actionable information.

### Authentication

Blueliv API may require authentication in some of the available resources. To authenticate himself, a given user must use his API token (get yours <a href="https://map.blueliv.com" target="_blank">here</a>), sent in the header of each HTTP request. For instance:

```
GET /v1/crimeserver/online
Host: freeapi.blueliv.com
Authorization: Bearer AbCdEf123456
Content-Type: application/json
Accept-Encoding: gzip, deflate
```

You can generate a new API token once a day, but it will invalidate you current one.

### Rate limit policy
Some of the API resources are protected with a rate limit, defined [here](#resources). Recommendations:

* Verify the error code (429) to confirm the throttling.
* Do not make burst of calls, spread out the calls throughout the day.
* Do smart fetching of data (important data, non duplicated data, etc). 
* Real-time API calls, such in the Crime Servers [resources](#crime-servers) are structured in a way you can stay up-to-date with the minimum requests possible and have mechanism to get up-to-date if you lose any update.

### Response format

Blueliv's API uses JSON as the format for all the responses.

## Resources

### Crime Servers

A Crime Server is an entity that stores relevant data (hosts, IPs, geolocation data, etc) about a given server that is used to perform some kind of malicious activity. An example of a Crime Server is shown below:
```
{
	"url" : "http://0rrkut2012.je.ro",
	"type" : "PHISHING",
	"country" : "KR",
	"status" : "ONLINE",
	"latitude" : 37.57,
	"longitude" : 126.98,
	"ip" : "66.232.140.226",
	"updatedAt" : "2014-11-25T13:53:25+0100",
	"firstSeenAt" : "2011-01-19T21:34:59+0100",
	"lastSeenAt" : "2011-01-19T21:34:59+0100"
}
```

The information provided by the Crime Servers’ end-points is cached for 360 minutes (6h). Requesting more frequently than that will not return any more data,
and will count against your rate limit usage. Metadata is included in the response in order to provide information about when this data was gener-
ated (**updated** field) and when new data will be available (**nextUpdate** field). An example of response is shown below:

```
{
	"crimeServers" : [{
			"url" : "http://0rrkut2012.je.ro",
			"type" : "PHISHING",
			"country" : "KR",
			"status" : "ONLINE",
			"latitude" : 37.57,
			"longitude" : 126.98,
			"ip" : "66.232.140.226",
			"updatedAt" : "2014-11-25T13:53:25+0100",
			"firstSeenAt" : "2011-01-19T21:34:59+0100",
			"lastSeenAt" : "2011-01-19T21:34:59+0100"
		}, {
			"url" : "http://hjadaolsbdhasog90.com/bot.exe",
			"type" : "MALWARE",
			"country" : "US",
			"status" : "ONLINE",
			"latitude" : 47.5839,
			"longitude" : -122.2995,
			"ip" : "54.213.50.75",
			"updatedAt" : "2014-11-10T18:04:30+0100",
			"firstSeenAt" : "2014-11-10T18:04:30+0100",
			"lastSeenAt" : "2014-11-10T18:04:30+0100"
		}
	],
	"meta": {
		"totalSize": 2,
		"updated": "2015-01-21T15:55:01+0000",
		"nextUpdate": "2015-01-21T16:10:01+0000"
	}
}
```

#### GET /v1/crimeserver/online

Returns an array of all current online Crime Servers.

Information   	| &nbsp;
------------- 	| -------------
Authentication  | Yes
Rate limit  	| 1/day

#### GET /v1/crimeserver/last

Returns the last 6 hours of Crime Servers’ updates.

Information   	| &nbsp;
------------- 	| -------------
Authentication  | Yes
Rate limit  	| 4/day

#### GET /v1/crimeserver/recent

Returns the last 24 hours Crime Servers’ updates.

Information   	| &nbsp;
------------- 	| -------------
Authentication  | Yes
Rate limit  	| 1/day

## SDKs
We maintain a list of SDKs to access our API:

* [Python](https://github.com/BluelivSecurity/api-python-sdk)

## Examples
This section shows how to programmatically get the Blueliv data feed in a local environment. This example has been developed using Python 2.7 and the Python `requests` module and uses the `BluelivAPI` Python library, available <a href="https://github.com/BluelivSecurity/api-python-sdk" target="_blank">here</a>.

To get all data from our feed is as easy as periodically call the `update()` method from `BluelivAPI` class. This method asks for a date as input. This input can be None if it is the first time you are using the API or a saved date from the last successful request. Given this, the update will know if your local environment is out of date or not and will call to the optimal end-point to update your local environment.

Three different resources are available:

1. `/online`: Returns all online crimeservers. It is used to start or restart your local environment.
2. `/last`: Return the last 6 hours of updates. It should be used to update your local environment.
3. `/recent`: Returns the last 24 hours of updates. This is a recovery mechanism and should be used to update your local environment if the user loses
the last updates.

The Python code available <a href="https://github.com/BluelivSecurity/api-python-sdk/blob/master/examples/crimeservers.py" target="_blank">here</a>, implements the behavior described above. Please note that this is a single call to Blueliv’s API. If you want to maintain your local data feed up-to-date, you may want to set-up a cron job for the effect.