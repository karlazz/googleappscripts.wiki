var today = new Date();  // UTC  
const yesterday = new Date(new Date().setDate(today.getDate() - 1));  
// don't do new Date(today.setDate(today.getDate() - 1)) because that will change today.    

// make a string converted from utc to local - in this case we are trimming off the minutes, but then formatting them back in  
let dateStr = data['utc_hour'];  
let new_date_obj = new Date(dateStr.split(' ') + '+00:00');  
var localtime = Utilities.formatDate(new_date_obj, SpreadsheetApp.getActive().getSpreadsheetTimeZone(), "Y-M-d H:mm");  

// when you write your datestring to a spreadsheet cell, it will probably get converted to a date time object, further confusing everything

