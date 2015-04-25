# API Overview     
The API provides a set of features, such as:     

* **Backup Operations:** This functionality enable users to save or restore a specific folder in the cloud provider. The structure of the remote folder is the same structure as the original folder.     
The backup/restore operations are resumable. In such a way that the user can stop or resume the backup of a long list of files. Whenever a large file is downloaded/uploaded, the API will split the file into smaller chunks and send/receive the file's parts separately. If all the parts are sent/received correctly, the resultant file is concatenated.     

* **Integrated authentication:** The API provides an integrated authentication mechanism that makes the authentication process easier. Depending on the authentication parameters of each cloud provider, the API informs the required parameters to be used.     

* **Credentials saving:** For a faster login, the user credentials are stored in a encrypted file associated to the local machine user. The authentication process need to be informed by the user just in the first time.     

* **Usable as a Java library or with REST interface for other languages:** The API can be utilised as a standard Java library or as a REST interface if a client written in other language than java is used. As Caboclo is written in Java, it is multi platform (i.e., runs on Windows, Linux, Mac or any system that has a java virtual machine).     

