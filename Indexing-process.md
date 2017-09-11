[[Importing process]] <- Indexing process -> [[Searching process]]


[[images/indexing-process.png]]

While the importer is sending the files, Solr is extracting the necessary data and generating an internal search index. For this, Solr uses its own indexing rules, but also some custom rules (implemented in this project). For example, a custom rule defines how the German umlauts must be processed.