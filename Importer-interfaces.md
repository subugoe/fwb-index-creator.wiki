[[images/importer-web-cli.png]]

The Importer has two user interfaces which are implemented in two distinct Maven submodules in the project. The third submodule contains all the core implementations that are used by both user interfaces. 

## Web interface

The web UI of the Importer is easy to use, because it basically consists of text input forms and buttons. It is connected to a Git repository which must be manipulated from outside. Having the correct commit displayed in the header section, you optionally enter your email address and click either on the "Live server" button or on the "Staging server" button to start the import into the respective server. While the import process is executing, a file with all the log messages is generated and also shown on the Importer web page. During the entire process, you have the possibility to break up the import. Since all the data are imported into the "offline" core, the actual FWB website will not be affected, up until the very last step of the process runs successfully. In any case, if you entered an email address, then the log output will be delivered to it.

The ease of use comes with a price. The web interface has to be configured up-front to fixed values. For example, local directories, Solr connection data, Git connection data, or mail server data are hidden in configuration files and cannot be changed from the web interface. Furthermore, all the import steps (converting, testing, uploading, etc.) are always executed, even though you might want to just quickly upload the previously converted files.

## Commandline interface

