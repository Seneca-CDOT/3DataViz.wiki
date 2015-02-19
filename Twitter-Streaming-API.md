###How to get it started

1. Create a twitter account.
2. Go to https://apps.twitter.com/ and login
3. Click "Create New App"
4. Fill out form and "Create your Twitter applicatoin"
5. Click on "Keys and Access Tokens" tab, and click "Create my access token"
6. In order to test it. Go to https://dev.twitter.com/streaming/reference/get/statuses/sample
   scroll down until you find OAuth Signature Generator
7. Select your recent created app
8. Click "Get OAuth Signature"
9. Copy cURL command lines and test it on your computer

###Node.js module

There is an app available from npm. It is easy to it to test Twitter Streaming API easily.

1. twitter
https://www.npmjs.com/package/twitter

**test.js**
```
var Twitter = require('twitter');
 
var client = new Twitter({
  consumer_key: 'QQAcvp4EqQ7kzt7X1hzbz8TcV',
  consumer_secret: '2gJthr5qPeuBdxOZBIoQIfrEm8ilFYpn5uJ7h5cvLigWiGLjEL',
  access_token_key: '2969256611-shFx17Q57hCL3cZzDmLiNmdSKkQKVGcnjwTwf7q',
  access_token_secret: 'VE5IFO9IGgd2EjG5IPCSlZbQN3Xpl9UHf0vrUvyAfb7su'
});

//var loc = [-122.75,36.8,-121.75,37.8];

client.stream('statuses/filter',
  {
    track: 'Love',
    language: 'en',
    // locations: loc    
  }, function(stream) {
  stream.on('data', function(tweet) {
    // console.log(tweet);
    if(tweet.geo){
      console.log("==========================")
      console.log("Name: "+ tweet.user.name);
      console.log("Tweet: "+ tweet.text);
      console.log(tweet.geo);
      console.log("ProfileImage: "+ tweet.user.profile_image_url)
      console.log("Timestamp: "+ tweet.timestamp_ms);
    }
  });
 
  stream.on('end', function() {
    console.log("end");
  });
 
  stream.on('error', function(error) {
    throw error;
  });

});
```

And run it by typing.
```
node test.js
```

###What data is available.

Pretty much data you can imagine from tweet.
- Tweet text (we can filter hash tag just adding '#')
- User information(name, location, description, profile image, language)
- geo location (Only user enables it)
- retweet count
- favorite count
- retweet info
- timestamp
and so on...

##Rate limiting
https://dev.twitter.com/streaming/overview/connecting
- If clients attempt to reconnect as often as possible will get rate limitation for while.
- If clients break a connection and reconnect frequently also get rate limitation.
- Twitter doesn't make public the specific number of connection attempts which will cause a rate limiting.