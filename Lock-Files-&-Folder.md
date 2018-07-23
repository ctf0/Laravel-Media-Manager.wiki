> ### SqLite Must Be Installed.
> however to use a different db, plz [check](https://github.com/ctf0/Laravel-Media-Manager/issues/47)

A new option for locking file/folder was added which basically disable **move/rename/delete/edit** for that item, if the item was a `folder` you won't be able to move items into it as well **BUT** you still can move to its nested folders.

## Notes

- locking a folder doesnt lock its content, which means you can still do any operation on any of its childrens.

- folder with locked items cant be deleted until all of its content are unlocked.