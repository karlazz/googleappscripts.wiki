[Spreadsheet docs](https://developers.google.com/apps-script/reference/spreadsheet/spreadsheet-app)

This is what I know about the spreadsheets:

-- Here is a way to open a sheet inside the currently active spreadsheet (your script is associated with a spreadsheet).

// reference the active spreadsheet, and drill to the sheet named Most Recent  
var ss = SpreadsheetApp.getActive().getSheetByName('Most Recent');   
// make this sheet active so you can read and write to it  
SpreadsheetApp.getActive().setActiveSheet(ss);  
// if you want to start fresh then clear it out, or you can append to it, or insert rows  
ss.clear();  
  
-- Here is a way to find and make a spreadsheet active  
// Lists the name of every file in the user's Drive.  
var files = DriveApp.getFiles();  
while (files.hasNext()) {  
  var file = files.next();  
  console.log(file.getName());  
 file.getId();  // get the id here ... match on name for instance ...
}  
// The code below makes the spreadsheet with key "1234567890" the active spreadsheet  
var ss = SpreadsheetApp.openById("1234567890");  
SpreadsheetApp.setActiveSpreadsheet(ss);  

// This code sets a sheet inside the active spreadsheet to be active, creates new if needed.  

    function setSpreadSheet(handle) {  
         var activeSpreadsheet = SpreadsheetApp.getActiveSpreadsheet();  
         var subidSheet = activeSpreadsheet.getSheetByName(handle);  
    
    if (subidSheet != null) {  
        activeSpreadsheet.setActiveSheet(subidSheet);  
    }  
    else {  
      subidSheet = activeSpreadsheet.insertSheet();  
      subidSheet.setName(handle);  
    }  
    return activeSpreadsheet.getActiveSheet();  
     } 