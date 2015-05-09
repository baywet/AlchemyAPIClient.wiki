[API Documentation](http://www.alchemyapi.com/api/relation-extraction)  
`public async Task<AlchemyRelationsResponse> GetRelations(string text, AlchemyClient client)`  
`{`  
`    var request = new AlchemyTextRelationsRequest(text, client)`  
`    {`  
`        Coreference = true,`  
`        Entities = true,`  
`        RequireEntities = true,`  
`        Disambiguate = true,`  
`        LinkedData = true,`  
`        Keywords = true,`  
`        MaxRetrieve = 40,`  
`        Sentiment = true,`  
`        ShowSourceText = true`  
`    };`  
`    return await request.GetResponse();`  
`}`  
also supports url and html see AlchemyUrlRelationsRequestand and AlchemyHtmlRelationsRequest