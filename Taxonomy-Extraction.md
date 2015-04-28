[API Description](http://www.alchemyapi.com/api/taxonomy)  
`public async Task<AlchemyTaxonomiesResponse> GetTaxonomies(string text, AlchemyClient client)`  
`{`  
`    var request = new AlchemyTextTaxonomiesRequest(text, client)`  
`    {`  
`    };`  
`    return await request.GetResponse();`  
`}`  
also supports targeted extraction if you specify a target  
also supports url or html see AlchemyUrlTaxonomiesRequest and AlchemyHtmlTaxonomiesRequest