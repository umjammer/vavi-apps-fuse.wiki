# OCR by Google Drive

## Automation OCR Process

 * upload a image to Google Drive
    * using googledrivefs

https://github.com/umjammer/vavi-apps-fuse/blob/c4d802993ad906520069510b9371a79c9f6780a0/src/test/java/GoogleOCR.java#L62-L64

 * export the image as a GDocs (OCR)
    * using googledrivefs GoogleDriveCopyOption

https://github.com/umjammer/vavi-apps-fuse/blob/c4d802993ad906520069510b9371a79c9f6780a0/src/test/java/GoogleOCR.java#L128

 * extract plain text from the GDocs
    * [reference](https://gist.github.com/umjammer/30b1977bfaa0c36241261016052669ae)

https://github.com/umjammer/vavi-apps-fuse/blob/c4d802993ad906520069510b9371a79c9f6780a0/src/test/java/GoogleOCR.java#L150-L165

## Program

https://github.com/umjammer/vavi-apps-fuse/blob/master/src/test/java/GoogleOCR.java