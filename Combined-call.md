[API Documentation](http://www.alchemyapi.com/api/combined-call)  
`public async Task<AlchemyCombinedResponse<IAlchemyAPIUrlCombinableRequest>> GetAuthor(Uri url, AlchemyClient client)`  
`{`  
`  var request = new AlchemyUrlCombinedRequest(AlchemyClientProvider.AlchemyClient.Value, new List<IAlchemyAPIUrlCombinableRequest>(){` 
                    `new AlchemyUrlAuthorRequest(url, AlchemyClientProvider.AlchemyClient.Value),`  
                    `new AlchemyUrlTitleRequest(url, AlchemyClientProvider.AlchemyClient.Value),`  
                    `new AlchemyUrlEntitiesRequest(url, AlchemyClientProvider.AlchemyClient.Value),`  
                    `new AlchemyUrlKeywordsRequest(url, AlchemyClientProvider.AlchemyClient.Value),`  
                    `new AlchemyUrlConceptsRequest(url, AlchemyClientProvider.AlchemyClient.Value),`  
                    `new AlchemyUrlRelationsRequest(url,AlchemyClientProvider.AlchemyClient.Value),`  
                    `new AlchemyUrlSentimentRequest(url, AlchemyClientProvider.AlchemyClient.Value),`  
                    `new AlchemyUrlTaxonomiesRequest(url, AlchemyClientProvider.AlchemyClient.Value)`  
                `});`  
`    return await request.GetResponse();`  
`}`  
Also supports the combination of Html Requests and Text Requests, but you cannot mixed the request type.
To know which requests can be combined look for those implementing ICombinableAlchemyAPIRequest.
Version 1.4 also introduced IAlchemyAPIHtmlRequest, IAlchemyAPITextRequest, IAlchemyAPIUrlRequest  to help you with polymorphism scenarios. 