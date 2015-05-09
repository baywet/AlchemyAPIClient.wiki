[API Documentation](http://www.alchemyapi.com/api/language-detection)  
`public async Task<AlchemyLanguageResponse> GetLanguage(string text, AlchemyClient client)`  
`{`  
`    var request = new AlchemyTextLanguageRequest(text, client)`  
`    {`   
`    };`  
`    return await request.GetResponse();`  
`}`  
also supports url or html see AlchemyUrlLanguageRequest and AlchemyHtmlLanguageRequest