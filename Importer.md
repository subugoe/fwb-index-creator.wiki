[[Searching process]] <- Converting and Importing -> 

[[images/importing-details.png]]

The Importer executes several steps:

* There is an Excel file that contains bibliography data. This file is parsed and converted into the Solr XML format. The result is saved into a temporary directory.

* All the dictionary data is contained in TEI XML files. The Importer reads those files one by one and converts them using an XSLT script. The resulting files contain Solr text fields, as well as larger HTML blocks that later can be presented to the user on the frontend website. The files are also saved into the temporary directory.

*  