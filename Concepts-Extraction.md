[API Documentation](http://www.alchemyapi.com/api/concept-tagging)  
`public async Task<AlchemyConceptsResponse> GetConcepts(string text, AlchemyClient client)`  
`{`  
`    var request = new AlchemyTextConceptsRequest(text, client)`  
`    {`  
`        KnowledgeGraph = true,`  
`        LinkedData = true,`  
`        ShowSourceText = true,`  
`        MaxRetrieve = 30`  
`    };`  
`    return await request.GetResponse();`  
`}`  
also supports url or html see AlchemyUrlConceptsRequest and AlchemyHtmlConceptsRequest