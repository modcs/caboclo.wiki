Welcome to the Caboclo API wiki!

Caboclo (**C**lient **A**PI for **B**ackup **o**n **Clo**ud) is a common API that allows backup and restore of a collection of objects as a single entity through different cloud storage services. The API is written in Java, and the REST version of the API allows programs written in different languages to create backups in several cloud providers (e.g., Amazon S3, Dropbox, Google Drive). By using Caboclo, developers can use various storage services through an unified API simplifying the development task.     

The API utilizes a unique control engine to manage the backups/restore operations despite the different approaches that each API adopts.     

![Caboclo Overview](https://dl.dropboxusercontent.com/u/7714747/caboclo-images/caboclo.png)  
Figure 1.1 - Caboclo Tool - High Level View     

Figure 1.1 presents the Caboclo high level view. A user program performs REST calls to Caboclo selecting the desired operation (e.g., data backup or restore) and the cloud environment (e.g., Amazon S3). Next, the user data is transferred from/to the cloud service. The supported cloud infrastructures are:     

* Amazon S3
* OpenStack
* Dropbox
* Microsoft OneDrive
* Google Drive     

The main objectives of this project are:      

* To provide a common API that allows backup and restore of files/folders using multiple cloud storage services.
* To handle a collection of objects as a single entity.
* To implemented the API as a set of RESTful web services. (i.e. not bound to any particular language).
* To be a MultiCloud, MultiPlatform (OS and Programming Language) environment.      

# API Overview     
The API provides a set of features, such as:     

* **Backup Operations:** This functionality enable users to save or restore a specific folder in the cloud provider. The structure of the remote folder is the same structure as the original folder.     
The backup/restore operations are resumable. In such a way that the user can stop or resume the backup of a long list of files. Whenever a large file is downloaded/uploaded, the API will split the file into smaller chunks and send/receive the file's parts separately. If all the parts are sent/received correctly, the resultant file is concatenated.     

* **Integrated authentication:** The API provides an integrated authentication mechanism that makes the authentication process easier. Depending on the authentication parameters of each cloud provider, the API informs the required parameters to be used.     

* **Credentials saving:** For a faster login, the user credentials are stored in a encrypted file associated to the local machine user. The authentication process need to be informed by the user just in the first time.     

* **Usable as a Java library or with REST interface for other languages:** The API can be utilised as a standard Java library or as a REST interface if a client written in other language than java is used. As Caboclo is written in Java, it is multi platform (i.e., runs on Windows, Linux, Mac or any system that has a java virtual machine).     

