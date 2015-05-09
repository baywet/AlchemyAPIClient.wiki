[API Documentation](http://www.alchemyapi.com/api/text-extraction)  
`public async Task<AlchemyTitleResponse> GetTitle(Uri url, AlchemyClient client)`  
`{`  
`    var request = new AlchemyUrlTitleRequest(url, client)`  
`    {`    
`        UseMetadata = true`   
`    };`  
`    return await request.GetResponse();`  
`}`  
also supports html see AlchemyHtmlTitleRequest