[Here's the list of mime types for files](https://developers.google.com/drive/api/guides/mime-types)  

// Gets a list of all files in Google Drive with the given name.  
// TODO(developer): Replace the file name with your own.  
const files = DriveApp.getFilesByName('Test');  

// Loops through the files and logs the MIME type to the console.  
while (files.hasNext()) {  
  const file = files.next();  
  console.log(file.getMimeType());  
}  

You can also get files by mime type using DriveApp.getFilesByType(mimeType). Not tested.  