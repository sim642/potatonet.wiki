We used Apache JMeter 3.1 to generate and execute performance tests.

### Configuration
Test plan configuration is shown on the following screenshot.
The following tests are executed on the [v2.0.0 tagged commit](https://github.com/sim642/potatonet/tree/v2.0.0) on the live test environment(https://potatonet.ee).

![Test plan configuration](./perf1.png)
 
#### HTTP Request Defaults

#### HTTP Cookie Manager
This element is responsible for storing the JSESSIONID cookies upon logging in.

#### Recording Controller
This controller was used to record requests from a browsing session.
Afterwards these recorded requests will be used for testing.

#### Once Only Controller
These elements will only be executed once in the beginning of a test for each thread.
This guarantees that authentication will be done only once.

##### Regular Expression Extractor
This is necessary to obtain the CSRF(Cross-Site Request Forgery) token from the initial `/login` HTTP GET request's repsonse 
in order to use the token for the authentication HTTP POST request to `/login`.

Following regular expression is used
```regexp
<input type="hidden" name="_csrf" value="(.+?)"/>
```
to fetch the CSRF token value.
#### Constant Throughput Timer
This limits throughput to only allow up to 120 requests per minute. 
Timer enables us to fulfil the requirement for the performance testing
```text
Lahendus tuleb katta jõudlustestidega mis simuleerivad 20 samaaegset kasutajat, 
kes teostavad iga 10 sekundi tagant mõne seisundit mittemuutva operatsiooni 
```

20 user agents will be configured in the Thread Group's configuration.

Thus, 20 agents, up to 120 seconds per minute -> 6 requests per minute per agent -> 1 request per 10 seconds for each agent

#### Summary Report
After letting the test run for two hours, we gathered the following results

![Summary Report](./perf2.png)

##### Analysis
From the previous summary report, we can see that the average request time for `/` and `/users/1` is over 0.5 seconds with 514 and 554 milliseconds taken respectively.
`/` being the mapping for the Feed view and `/users/1` maps to Tiit Oja's profile. 
Longer response times for the mentioned mappings can be explained with the necessity to load 50 posts for both of the mentioned views.

Initial authentication requests were done only 20 times. Due to small sample size, we can not make any conclusions of it.

#### Response Time Graph

Data points are set in a 300 second interval.

![Response Time Graph](./perf3.png)

From the graph we can see that the response time fluctuates from time to time.
This is probably 

### Conclusion
In order to improve performance, we should lower the amount of posts initially loaded in user's profiles and feed.
Otherwise, 20 concurrent users should not cause any problems to our server/webapp.
