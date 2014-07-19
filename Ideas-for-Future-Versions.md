### Project Scope
* Index CMS pages, show short text above product results, like Google results 
* Add separate fields to Solr index, using [dynamic fields](http://www.triquanta.nl/blog/mastering-solr-part-ii-solr-request-en-schemaxml) or schema updating [using the REST API](https://wiki.apache.org/solr/SchemaRESTAPI) [SOLR-5287](https://issues.apache.org/jira/browse/SOLR-5287)
* Make layered navigation based on Solr.
* Allow to choose Search Weight per attribute

### Frontend
* When auto correcting typos in search terms, show what we did search for instead. [Example](http://magento.yasova.org/search/?q=sonivaio)
* Show direct results in autosuggest window, [for example like this](http://www.magentocommerce.com/magento-connect/media/catalog/product/cache/9/image/9df78eab33525d08d6e5fb8d27136e95/6/-/6-autocomplete_1_1.jpg).
* Making autocomplete perform faster during typing instead of after the last keystroke.

### Inner workings
* Improve performance on auto suggest
* Better separation of timeouts between connect, search/suggest and reindex
* Ability to use separate Solr cores for each store view, using multiple endpoints
* Fix search for "sonivaio" with demo data. [SolrBridge can do this.](http://magento.yasova.org/search/?q=sonivaio)
* Add option to enable searching for partial words

### Configuration Screen
* Add [check of schema](http://localhost:8983/solr/admin/file/?contentType=text/xml;charset=utf-8&file=schema.xml) to "Test Connection"
* Improve Self Test to test autocomplete, "did you mean", typo correction.

### Development Tools
* Remove gitignore stuff, since we use Modman to develop these days
* Add functionality tests, for example based on https://github.com/MageTest/BehatMage