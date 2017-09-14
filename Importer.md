[[Searching process]] <- Converting and Importing -> 

[[images/importing-details.png]]

The Importer executes several steps:

* There is an Excel file that contains bibliography data. This file is parsed and converted into the Solr XML format. The result is saved into a temporary directory.

* All the dictionary data is contained in TEI XML files. The Importer reads those files one by one and converts them using an XSLT script. The resulting files contain Solr text fields, as well as larger HTML blocks that later can be presented to the user on the frontend website. The files are also saved into the temporary directory.

* (Not shown in the diagram) Next, the generated HTML blocks are read from the Solr XML files in the temporary directory. The text of the blocks is compared to the text in the original TEI files. This step is there purely for testing purposes.

* (Not shown in the diagram) The Solr core is being prepared for the import. All the data in the core is deleted and the core is reloaded.

* All the generated Solr XML files are sent via HTTP to Solr.