[[Searching process]] <- Converting and Importing -> 

[[images/importing-details.png]]

The Importer executes several steps:

* There is an Excel file that contains bibliography data. This file is parsed and converted into the Solr XML format. The result is saved into a temporary directory.

* All the dictionary data is contained in TEI XML files. The Importer reads those files one by one and converts them using an XSLT script. The resulting files contain Solr text fields, as well as larger HTML blocks that later can be presented to the user on the frontend website. The files are also saved into the temporary directory.

* (Not shown in the diagram) Next, the generated HTML blocks are read from the Solr XML files in the temporary directory. The text of the blocks is compared to the text in the original TEI files. This step is there purely for testing purposes.

* (Not shown in the diagram) The Solr core is being prepared for the import. All the data in the core is deleted and the core is reloaded. This core is an "offline" core, i. e., its data is not shown in the frontend. The "online" core remains untouched in this step.

* All the generated Solr XML files are sent via HTTP to Solr, into the "offline" core.

* (Not shown in the diagram) The Importer executes some basic test queries on the Solr core to make sure that the Solr index has been created successfully.

* (Not shown in the diagram) Finally, the "online" core and the "offline" core are swapped, so that now the newly imported data can be consumed by the frontend.

During the whole import process, the Importer generates a log file. Optionally, if you enter an email address (or several, separated by comma or semicolon), then the Importer sends out the contents of the log file.