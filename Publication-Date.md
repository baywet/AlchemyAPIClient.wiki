[API Documentation](http://www.alchemyapi.com/api/publication-date)  
`public async Task<AlchemyPublicationDateResponse> GetPublicationDate(Uri url, AlchemyClient client)`  
`{`  
`    var request = new AlchemyUrlPublicationDateRequest(url, client)`  
`    {`  
`    };`  
`    return await request.GetResponse();`  
`}`  
also supports html AlchemyHtmlPublicationDateRequest.  
Can be combined