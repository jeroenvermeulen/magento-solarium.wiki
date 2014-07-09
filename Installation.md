# Installation Instructions

* Install a Solr Server
* Make sure it is running
* Copy `schema.xml` and `solrconfig.xml` from the `app/code/community/JeroenVermeulen/Solarium/docs` dir to the `solr/config` dir inside the Solr Server dir.
* Restart the Solr Server
* Install this module
* In Magento: Flush Cache Storage
* Log out from Magento and log back in
* Configure & test via: System > Configuration > CATALOG > Solarium Search
* Reindex the "Catalog Search Index"
* Test normal searching in the webshop
* Test searching with a small typo in a larger word, this must return results
