[[images/importer-web-cli.png]]

The Importer has two user interfaces which are implemented in two distinct Maven submodules in the project. The third submodule contains all the core implementations that are used by both user interfaces. 

## Web interface

The web UI of the Importer is easy to use, because it basically consists of text input forms and buttons. It is connected to a Git repository which must be manipulated from outside. Having the correct commit message displayed in the header section, you optionally enter your email address and click either on the "Live server" button or on the "Staging server" button to start the import into the respective server. While the import process is executing, a file with all the log messages is generated and also shown on the Importer web page. During the entire process, you have the possibility to break up the import. Since all the data are imported into the "offline" core, the actual FWB website will not be affected until the very last step of the process runs successfully. In any case, if you entered an email address, then the log output will be delivered to it.

The ease of use comes with a price. The web interface has to be configured up-front to fixed values. For example, local directories, Solr connection data, Git connection data, or mail server data are hidden in configuration files and cannot be changed from the web interface. Furthermore, all the import steps (converting, testing, uploading, etc.) are always executed, even though you might want to just quickly upload the previously converted files.

## Commandline interface

The commandline interface is more flexible than the web interface, but is harder to use. In general, you deliver paths to local directories (input, output), the path to the Excel file containing bibliography entries, Solr URL and other Solr infos, and the Importer does its job. The log messages are printed directly to the standard output (STDOUT). There are no configuration files, since all the necessary information is given as commandline arguments. The commandline interface tool cannot deal with git nor with mail delivery, so those are things that you have to do yourself. One advantage of this interface is that you can run only one or some specified steps of the import process. Also, you can run it on any system with a Java installation and don't need a web server, a free network port, or a web browser to use it.

To get more information on the exact syntax, run the tool with the '-help' option.