currently we have only one way to download files, but when you try to download a multiple items, your machine/device downloads folder quickly becomes a mess.

so to solve that, we now have 2 options for downloading files

- 1- you can download separate files like normal.
- 2- download selected files as a **.zip** file.

## so starting from `v2.3.6`

you can chose to download the selected files either
 - as a zip file
 - or as a normal seperate files.

also you'll be able to download folders, but for this one it's only zip option available.

<br>

## Notes

- we don't persist the folder structure when we zip a folder with nested directories,  
rather we list all of its files & put them all into the same level,  
however if you still want the same structure, you're better off zipping each nested folder contents on its own.