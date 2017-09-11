[[Indexing process]] <- Searching process -> [[Converting and Importing]]


[[images/searching-process.png]]

Solr contains some customized components that can alter the incoming and the outgoing data. When a query from the frontend arrives, the query string and other parameters might be changed by a custom search handler. For example, there are handlers called "/search", "/list", or "/suggest" which manage more specific tasks than the general "/select" handler. The altered parameters are then used to search in the index.

The results returned from the index can also go through a customized component, called post-processor in the image. For example, the highlighting snippets might be restructured before being sent to the frontend.
