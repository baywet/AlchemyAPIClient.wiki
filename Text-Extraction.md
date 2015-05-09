[API Documentation](http://www.alchemyapi.com/api/text-extraction)  
`public async Task<AlchemyTextResponse> GetCleanText(Uri url, AlchemyClient client)`  
`{`  
`    var request = new AlchemyUrlCleanTextRequest(url, client)`  
`    {`  
`        ExtractLinks = true,`  
`        UseMetadata = true`   
`    };`  
`    return await request.GetResponse();`  
`}`  
also supports html and RawText see AlchemyHtmlCleanTextRequest, AlchemyUrlRawTextRequestand AlchemyHtmlRawTextRequest