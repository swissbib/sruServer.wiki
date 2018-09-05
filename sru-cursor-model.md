## Background
The swissbib SRU interface is based on a SearchEngine (SOLR).
Especially for search engines running in distributed mode allowing deep paging is nearly prohibited.
(For a more detailed description compare [Pagination of results](https://lucene.apache.org/solr/guide/7_3/pagination-of-results.html) 
Because of this reason the usual paging used with SRU (using the queryParameters startRecord and maximumRecords [(overview of SRU query parameters)](https://www.loc.gov/standards/sru/sru-1-2.html) is limited to a fixed number (at the moment 50000 documents)

To provide clients the possibility to fetch a huge amount of documents (bulk request) we implemented the SOLR cursor model although this is not compatible with SRU standard.

## How to use it
We added an additional query parameter "cursor=" which indicates and starts the use of cursor on the server side
```text
http://testsru.swissbib.ch/sru/search/defaultdb?query= dc.anywhere = hello world&operation=searchRetrieve&recordSchema=info:srw/schema/1/marcxml-v1.1-light&maximumRecords=10&startRecord=0&recordPacking=XML&availableDBs=defaultdb&cursor=

```
