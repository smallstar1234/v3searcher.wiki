The url is captured by regex by django from urls.py following "/search/?q=" style. \
(https://v3searcher.herokuapp.com/search/?q=lectures) \

## Output:

` { # "query": "lecture", "results": { "google": { "text": "These lectures were recorded during Winter Quarter 2007-08. The material is not \ntoo far from the current material, but you'd be better off watching the current\u00a0...", "url": "https://www.googleapis.com/customsearch/v1?key=AIzaSyANJy6pmMe1B4DB4QmLelV4FGYru7WG6do&cx=017576662512468239146:omuauf_lfve&q=lecture" }, "duckduckgo": { "text": "A lecture is an oral presentation intended to present information or teach people about a particular subject, for example by a university or college teacher. Lectures are used to convey critical information, history, background, theories, and equations. A politician's speech, a minister's sermon, or even a businessman's sales presentation may be similar in form to a lecture. Usually the lecturer will stand at the front of the room and recite information relevant to the lecture's content.", "url": "http://api.duckduckgo.com/?q=lecture&format=json" }, "twitter": { "text": [ "RT @sagarcasm: Sehwag preaching a moral science lecture be like https://t.co/kF3LOfeHKl" ], "url": "https://example.com?q=lecture" } } } `

It then calls search function which then calls main_thread which is set to join in 1 second.\
The main func calls 3 threads sending request to google, twitter, DuckDuckgo APIs.\
The result array for each search contains its original url and the search result which is initialized to "Resource unavailable" if any thread wasn't able to finish in time, then this error message could be displayed.\
\
The DuckDuckGo search bug has bug. The query field will be only take 1 word as input. Space separated words in query for example:\
http://api.duckduckgo.com/?q='lectures today'&format=json won't work.
Tried even substituting the space with '%20' , '+' eg: lectures%20today; lectures+today; still didn't work.\
\
Finally the results are aggregated into JSON format using json.dumps().  

