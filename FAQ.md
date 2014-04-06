### Q: I have an Error about QueryElevationComponent and "MA147LL/A"
Caused by: org.apache.solr.common.SolrException: Error initializing QueryElevationComponent.
	at org.apache.solr.handler.component.QueryElevationComponent.inform(QueryElevationComponent.java:202)
	at org.apache.solr.core.SolrResourceLoader.inform(SolrResourceLoader.java:527)
	at org.apache.solr.core.SolrCore.<init>(SolrCore.java:594)
	... 34 more
Caused by: java.lang.NumberFormatException: For input string: "MA147LL/A"
### A: Replace the example elevate.xml by an empty file.
The Solr example configs include a file `elevate.xml` which influences the results when searching for "foo bar" or "ipad". Please replace this file by an empty file and restart Solr.
