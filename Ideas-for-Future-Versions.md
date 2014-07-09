* Autocomplete on multiple words, is this possible?
* Offer the option to used "Did you mean..." instead of only auto correcting search terms and searching on the corrected terms.
* Better separation of timeouts between connect, search/suggest and reindex
* Ability to use separate Solr cores for each store view, using multiple endpoints
* Add [check of schema](http://localhost:8983/solr/admin/file/?contentType=text/xml;charset=utf-8&file=schema.xml) to "Test Connection"
* Index CMS pages, show short text above product results, like Google results 
* Fix search for "sonivaio" with demo data. [SolrBridge can do this.](http://magento.yasova.org/search/?q=sonivaio)
* Add separate fields to Solr index, using [dynamic fields](http://www.triquanta.nl/blog/mastering-solr-part-ii-solr-request-en-schemaxml) or schema updating [using the REST API](https://wiki.apache.org/solr/SchemaRESTAPI) [SOLR-5287](https://issues.apache.org/jira/browse/SOLR-5287)
* Make layered navigation based on Solr.
* Allow to choose Search Weight per attribute
* Add complete self-test to Config screen
* Add functionality tests, for example based on https://github.com/MageTest/BehatMage