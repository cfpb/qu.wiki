## REST and HATEOAS

* [Hypertext Application Language](http://stateless.co/hal_specification.html)
* [The HAL Browser](http://haltalk.herokuapp.com/explorer/browser.html#/)
* [Collection+JSON Hypermedia Type](http://amundsen.com/media-types/collection/)
* [Why HATEOAS](http://www.slideshare.net/trilancer/why-hateoas-1547275)
* [From REST to HATEOAS](http://www.smartjava.org/content/presentation-rest-hateoas)
* [The REST Cookbook](http://restcookbook.com/)
* [The Link HTTP Header](http://tools.ietf.org/html/rfc5988#section-5)

## Data API Standards

* [White House API Standards][whapi]

  These standards are proposed by the White House for their current and future APIs. We should adhere to them as much as possible in order to foster good will and ease of reuse between government entities.

* [Open Data Protocol (OData)][odata]

  OData is incredibly comprehensive and is a standard supported by Microsoft, IBM, and the [Open Government Data Initiative (OGDI)][ogdi]. However, it's incredibly complex, and the best tools for working with it are all .NET. Not sure supporting this is feasible/a good idea. Looking at the [examples from Netflix][nf_examples] will give you a good idea of how complex this can be.
  
* [Open Data Protocols/Simple Data Format][odp]

  This couldn't have a more confusing name if it tried. Much simpler, much easier to implement set of proposed standards. Problem: lots and lots of open questions, not a lot of answers. Specifications are still being made. This is good, as it allows us flexibility; it's not so great, in that it means we are pretty much making it up. The metadata format should be expanded to work more like [DSPL][dspl].
  
* [Dataset Publishing Language (DSPL)][dspl]

  Google's standard for creating datasets to import into the [Google Public Data Explorer][gpde]. I love this one, although it's pretty complex. The metadata that you give it will allow us to automatically generate API parameters. This doesn't include a standard for the API, just for the dataset.
  
* [Getting Started with SODA 2.0][soda]

  Socrata's Open Data API isn't a bad place to start for designing our API. In particular, the SODA2 [SoQL query language][soql] looks easy to implement and yet is full-featured.
  
* [Swagger][swagger]

  Swagger is a specification for programatically describing an API, allowing it to be discoverable, as well as a set of tools for documenting and consuming Swagger-compatible APIs.

[odata]: http://www.odata.org/
[ogdi]: http://ogdisdk.cloudapp.net/
[nf_examples]: http://developer.netflix.com/docs/oData_Catalog
[odp]: http://www.dataprotocols.org/en/latest/
[dspl]: https://developers.google.com/public-data/docs/tutorial
[gpde]: http://www.google.com/publicdata/home
[soda]: http://dev.socrata.com/consumers/getting-started/
[soql]: http://dev.socrata.com/docs/queries
[swagger]: http://swagger.wordnik.com/
[whapi]: https://github.com/WhiteHouse/api-standards