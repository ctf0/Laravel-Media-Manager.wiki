currently we have only one way to download files, but when you try to download a multiple items, your download folder quickly becomes a miss.

so to solve that, we now have 2 options for downloading files
 1- you can download like normal, separate files.
 2- download selected files as a .zip file.

if you decided to go with the second option, you will need to install a couple of extra packages

```bash
yarn add file-saver jszip jszip-utils
// or
npm install file-saver jszip jszip-utils --save
```

and that's it, we already take care of everything else & if none of those packages is found we will fallback to the default separate file saving.

also to make things easier, the zip file will be named after the current folder name or “media_manager” if you were at the root.