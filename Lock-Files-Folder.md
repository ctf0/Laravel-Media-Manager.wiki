A new option for locking file/folder was added which basically disable **move/rename/delete** for that item.

> ### Notes

- each time you lock/unlock an item, an ajax request is made to the server to update the locked items list "if you have better option am all ears 👂".

- locking a folder doesnt lock its content, which means you can still do any operation on any of its childs.
however if you want to lock all of its content as well, then
  - navigate into the folder 
  - select all of its files 
  - lock all of them.