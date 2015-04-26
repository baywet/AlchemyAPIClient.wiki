[API Documentation](http://www.alchemyapi.com/api/keyword-extraction)  
`public async Task<AlchemyKeywordsResponse> GetKeywords(string text, AlchemyClient client)` 
`{` 
`    var request = new AlchemyTextKeywordsRequest(text, client)`  
`    {`  
`        KnowledgeGraph = true,`  
`        ShowSourceText = true,`  
`        MaxRetrieve = 30,`  
`        Sentiment = true,`  
`        KeyWordExtractModeText = KeyWordExtractModeType.Normal`  
`    };`  
`    return await request.GetResponse();`  
`}`  
also supports url or html see AlchemyUrlKeywordsRequest and AlchemyHtmlKeywordsRequest