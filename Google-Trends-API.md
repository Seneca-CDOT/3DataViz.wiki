Results of my research on how to get data out of Google Trends:

1. Google doesn't allow AJAX requests by CROS policy.
2. JSONP does allow to work it around, but the MIME type of returned object is text/html, where JSONP expects javascript/application, so you can't get this data.
3. If you are requesting using CURL, it will be eventually blocked, because Google allows 4 requests per day from bots.
4. There is no official API.

So the only way to get data is to manually enter the request to the url bar, which cannot be automated.

For now I put it off till there is another solution pops up or they released an API.

Here are the links that helped me:

http://techslides.com/hacking-the-google-trends-api
http://stackoverflow.com/questions/7805711/javascript-json-google-trends-api

I might be missing something and simply haven't tried it, so any ideas are welcome! 