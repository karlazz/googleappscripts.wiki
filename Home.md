This is my way to organize what I have learned about Google appscripts.

script.google.com has all your scripts

people can share scripts with you, scripts tied to a spreadsheet or to a doc will be shared when the file is shared with you

In a spreadsheet, you can access the associated scripts by going to Extensions/App Scripts.

Inside the editor, you can have multiple 'files' associated with the project.

On the left sidebar, you can access the trigger UI and the execution log UI, among other things.

You can log from your scripts using Logger.log(message).  console.log works as usual, and does not write to the execution log.

Triggers can be set up to run different functions inside your project.

You can trigger scripts when a document opens or closes or changes.  Look for onOpen in the google documentation and go from there.