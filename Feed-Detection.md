[API Documentation](http://www.alchemyapi.com/api/feed-detection)  
`public async Task<AlchemyFeedResponse> GetFeed(Uri url, AlchemyClient client)`  
`{`  
`    var request = new AlchemyUrlFeedRequest(url, client)`  
`    {`  
`    };`  
`    return await request.GetResponse();`  
`}`  
also supports html AlchemyHtmlFeedRequest.  
Can be combined