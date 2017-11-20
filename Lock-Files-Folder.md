A new option for locking file/folder was added which basically disable **move/rename/delete** for that item.

> ### Notes

- each time you lock/unlock an item, an ajax request is made to the server to update the locked items list "if you have better option am all ears 👂".

- locking a folder doesnt lock its content, which means 
  + you can still do any operation on any of its childs
  + you can move files into it

however, if you still want to lock its content as well, then you have 2 options
  - navigate into the folder & select all of its files then lock all of them.
  - use [Folder Restriction](https://github.com/ctf0/Laravel-Media-Manager/wiki/Folder-Restriction)