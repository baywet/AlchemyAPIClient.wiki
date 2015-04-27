[API Description](http://www.alchemyapi.com/api/sentiment-analysis) 
#Not yet in the nuget but in the sources, will be pushed with version 1.2
`public static async Task<AlchemySentimentResponse> GetSentiment(string text, AlchemyClient client)`  
`{`  
`    var request = new AlchemyTextSentimentRequest(text, client)`  
`    {`  
`         ShowSourceText = true,`  
`         ThrowExceptionsOnErrors = false`  
`    };`  
`    return await request.GetResponse();`  
`}`  
also supports targeted extraction if you specify a target  
also supports url or html see AlchemyUrlSentimentRequest and AlchemyHtmlSentimentRequest