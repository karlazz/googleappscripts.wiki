[Drive App Documentation](https://developers.google.com/apps-script/reference/drive/drive-app)

// Logs the name of every file in the user's Drive.  
var files = DriveApp.getFiles();  
while (files.hasNext()) {  
  var file = files.next();  
  console.log(file.getName());  
}  

// Logs the name of every folder in the user's Drive.  
var files = DriveApp.getFolders();  
while (files.hasNext()) {  
  var file = files.next();  
  console.log(file.getName());  
}  
  
// trashing files, for instance  
var files = DriveApp.getFilesByName('Untitled spreadsheet');  
while (files.hasNext()) {  
  var file = files.next();  
  if (new Date() - file.getLastUpdated() > 7 * 24 * 60 * 60 * 1000) {  
    file.setTrashed(true);  
  }
}