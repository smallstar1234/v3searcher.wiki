The url is captured by regex by django from urls.py following "/search/?q=" style. \
[Sample url](https://v3searcher.herokuapp.com/search/?q=lectures) \
It then calls search function which then calls main_thread which is set to join in 1 second.\
The main func calls 3 threads sending request to google, twitter, DuckDuckgo APIs.\
The result array for each search contains its original url and the search result which is initialized to "Resource unavailable" if any thread wasn't able to finish in time, then this error message could be displayed.\
\
The DuckDuckGo search bug has bug. The query field will be only take 1 word as input. Space separated words in query for example http://api.duckduckgo.com/?q=lectures today&format=json won't work.\
Tried even substituting the space with '%20' , '+' eg: lectures%20today; lectures+today; still didn't work.\
\
Finally the results are aggregated into JSON format using json.dumps().  

