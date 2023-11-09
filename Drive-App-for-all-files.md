[Drive App Documentation](https://developers.google.com/apps-script/reference/drive/drive-app)

// Logs the name of every file in the user's Drive.  
var files = DriveApp.getFiles();  
while (files.hasNext()) {  
  var file = files.next();  
  console.log(file.getName());  
}  