[API Documentation](http://www.alchemyapi.com/api/author-extraction)  
`public async Task<AlchemyAuthorResponse> GetAuthor(Uri url, AlchemyClient client)`  
`{`  
`    var request = new AlchemyUrlAuthorRequest(url, client)`  
`    {`  
`    };`  
`    return await request.GetResponse();`  
`}`  
also supports html AlchemyHtmlAuthorRequest