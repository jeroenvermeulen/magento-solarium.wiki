* Install a Solr Server, version 3.x or 4.x
* Make sure it is running
* Copy [schema.xml](https://github.com/jeroenvermeulen/magento-solarium/blob/master/app/code/community/JeroenVermeulen/Solarium/docs/schema.xml) and [solrconfig.xml](https://github.com/jeroenvermeulen/magento-solarium/blob/master/app/code/community/JeroenVermeulen/Solarium/docs/solrconfig.xml) from the `app/code/community/JeroenVermeulen/Solarium/docs` dir to the `solr/config` dir inside the Solr Server dir.
* Restart the Solr Server
* Install this module
* In Magento: Flush Cache Storage
* Log out from Magento and log back in
* Configure & test via: System > Configuration > CATALOG > Solarium Search
* Reindex the "Catalog Search Index"
* Test normal searching in the webshop
* Test searching with a small typo in a larger word, this must return results
