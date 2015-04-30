[API Documentation](http://www.alchemyapi.com/api/authors-extraction)  
`public async Task<AlchemyAuthorsResponse> GetAuthors(Uri url, AlchemyClient client)`  
`{`  
`    var request = new AlchemyUrlAuthorsRequest(url, client)`  
`    {`  
`    };`  
`    return await request.GetResponse();`  
`}`  
also supports html AlchemyHtmlAuthorsRequest