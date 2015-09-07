# Basic executable options
Get youtube-dl.rb's usable executable's version 
```ruby
YoutubeDL.binary_version # => "2015.09.03"
```

## Extractors
```ruby
YoutubeDL.extractors 
# => ["1tv",
 "1up.com",
 "220.ro",
 "22tracks:genre",
 "22tracks:track",
 ...
 "YourUpload",
 "youtube",
 "youtube:channel",
 "youtube:favorites",
 "youtube:history",
 "youtube:playlist",
 "youtube:recommended",
 "youtube:search",
 "youtube:search:date",
 "youtube:search_url",
 "youtube:show",
 "youtube:subscriptions",
 "youtube:truncated_id",
 "youtube:truncated_url",
 "youtube:user",
 "youtube:watchlater",
 "Zapiks",
 "ZDF",
 "ZDFChannel",
 "zingmp3:album",
 "zingmp3:song"]
```

## User Agent

Returns the current browser's identification

```ruby
YoutubeDL.user_agent
# => "Mozilla/5.0 (X11; Linux x86_64; rv:10.0) Gecko/20150101 Firefox/20.0 (Chrome)"
```

