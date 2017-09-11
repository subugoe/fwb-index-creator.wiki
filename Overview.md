[[Home]] <- Overview -> [[Importing process]] 


This section shows a high-level, architectural view of the project. The subsections go a little bit more into details of the involved processes.

This is an overview of the project's main components:

[[images/components.png]]

The importer generates the index and imports it into Solr. After that, the PHP frontend can search in the Solr index and present the results to the user.

On these pages we describe the importer module and the Solr backend module in detail. The documentation of the frontend module can be found under https://github.com/subugoe/fwb-app.