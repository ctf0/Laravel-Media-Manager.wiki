up until now you were limited to what come pre-made with the package, but what if you wanted to do some extra operations to the uploaded file ?!! for example  

**re-encode a video file,  
convert an audio file,  
change the width & height of an image,  
etc..**

so to achieve that a new config key is added
```php
'controller' => '\ctf0\MediaManager\Controllers\MediaController',
```

which you can use to switch the package controller to a custom one of your own, however for the most part you'll mostly be interested in the uploading process, so for that you'll need to edit the `storeFile()` method ex.
```php
<?php

namespace App\Http\Controllers;

use ctf0\MediaManager\Controllers\MediaController;

class MyAwesomeController extends MediaController
{
    
    /**
     * save file to disk.
     *
     * @param [type] $item        
     * @param [type] $upload_path
     * @param [type] $file_name
     *
     * @return file path
     */
    protected function storeFile($item, $upload_path, $file_name)
    {
        // do you stuff
        // ...
        
        // save the file
        return $item->storeAs($upload_path, $file_name, $this->fileSystem);
    }
}
```
<br>
<br>

> ### `v3.0.4` 
> we also have a new method to allow / disallow uploading the file
> this method controls all upload types `file upload, url upload, image editing upload`

```php
/**
 * allow/disallow user upload.
 *
 * @param [type] $file [raw uploaded file]
 *
 * @return boolean
 */
protected function allowUpload($file = null)
{
    return true;
}
```

### PS >
- if u use any [auto image optimizer](https://github.com/spatie/laravel-image-optimizer#using-the-middleware), now the user will stay on hold until all the uploads are optimized just to find out that he is not allowed to upload any, therefor a new method is added so you can do exactly the same but after you checked for the allowance.

<br>
<br>

> ### `v3.0.5` 
> you can auto optimize the uploaded file same as the middleware but with more control

```php
/**
 * do something to file b4 its saved to the server.
 *
* @param Symfony\Component\HttpFoundation\File\UploadedFile $file
 *
 * @return Symfony\Component\HttpFoundation\File\UploadedFile $file
 */
protected function optimizeUpload(UploadedFile $file)
{
    app(\Spatie\ImageOptimizer\OptimizerChain::class)->optimize($file->getPathname());

    return $file;
}
```