[[Overview]] <- Importing process -> [[Indexing process]]


[[images/importing-process.png]]

The importer reads TEI files from a local directory. In a production environment, the directory should be connected to a remote Git repository. While reading the TEI files, the importer processes them with an XSLT script and generates XML files which can be imported into Solr. Finally, those files are sent to Solr via HTTP.
