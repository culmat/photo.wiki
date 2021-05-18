The remote disk ( or remote ) is where originals and meta data is stored.

* Originals are stored under /_YEAR_/_MONTH_/_HASHCODE_._EXT_
  * Originals are never overwritten. The hash code in the file name is the unique identifier and discourages from renaming which would break the link to the file
* Meta data is stored in the image file as much as possible and otherwise in human readable form in the _META_ folder
* We do not rely on specific features of the files system or access protocol. The remote disk access is tested via [NFS](https://en.wikipedia.org/wiki/Network_File_System), [FTP](https://en.wikipedia.org/wiki/File_Transfer_Protocol) and [WebDAV](https://en.wikipedia.org/wiki/WebDAV) and should work with others like [S3](https://en.wikipedia.org/wiki/Amazon_S3), [Ceph](https://ceph.io/) and the like. 
 

