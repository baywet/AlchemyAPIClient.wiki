[API Description](http://www.alchemyapi.com/api/entity-extraction)  
`public async Task<AlchemyEntitiesResponse> GetEntities(string text, AlchemyClient client)`  
`{`  
`    var request = new AlchemyTextEntitiesRequest(text, client)`  
`    {`  
`        Coreference = true,`  
`        Disambiguate = true,`  
`        KnowledgeGraph = true,`  
`        LinkedData = true,`  
`        Quotations = true,`  
`        Sentiment = true,`  
`        ShowSourceText = true,`  
`        StructuredEntities = true,`  
`        MaxRetrieve = 30`  
`    };`  
`    return await request.GetResponse();`  
`}`  
also supports url or html see AlchemyUrlEntitiesRequest and AlchemyHtmlEntitiesRequest