[API Description](http://www.alchemyapi.com/api/sentiment-analysis)  
`public async Task<AlchemySentimentResponse> GetSentiment(string text, AlchemyClient client)`  
`{`  
`    var request = new AlchemyTextSentimentRequest(text, client)`  
`    {`  
`         ShowSourceText = true,`  
`    };`  
`    return await request.GetResponse();`  
`}`  
also supports targeted extraction if you specify a target  
also supports url or html see AlchemyUrlSentimentRequest and AlchemyHtmlSentimentRequest