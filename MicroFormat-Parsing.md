[API Documentation](http://www.alchemyapi.com/api/microformats-parsing)  
`public async Task<AlchemyMicroFormatResponse> GetMicroFormat(Uri url, AlchemyClient client)`  
`{`  
`    var request = new AlchemyUrlMicroFormatRequest(url, client)`  
`    {`  
`    };`  
`    return await request.GetResponse();`  
`}`  
also supports html AlchemyHtmlMicroFormatRequest