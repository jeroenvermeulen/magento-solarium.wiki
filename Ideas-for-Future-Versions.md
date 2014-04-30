* Offer the option to used "Did you mean..." instead of only auto correcting search terms and searching on the corrected terms.
* Build own index with separate fields instead of copying fulltext index
* Fix search for "sonivaio" with demo data. [SolrBridge can do this.](http://magento.yasova.org/search/?q=sonivaio)
* Make layered navigation based on Solr.
* Autocomplete suggestions in search box
* Ability to use separate Solr cores for each store view, using multiple endpoints
* Catch error when Solr returns a product which does not (longer) exist in the database.

##  Already in progress

* Solr Http password protection
* Split texts into multi-string field 