## Locale Storage "history layer"
- keep track of current directory, selected file, locked items list, etc..

<br>

## IndexedDb "cache layer"
> starting from `v2.4.0`, any call to the server will be cached  
> ***from `v3.0.0` cache will be auto invalidated which also work as a garbage collector for the db***
>
>this means that files loading could be 5x-10x faster than without the cache, so even for those with slow connection you still get a frustration-free experience 💪💥🚀.  

[Which Caching Mechanism To Include Poll](https://github.com/ctf0/Laravel-Media-Manager/issues/29)

- cache ajax requests to get the manager content "files & directories".

- also used for audio info to avoid extra call on sub-clicks

<br>

## Cache Api "image offline caching" 
> in `v2.5.3` a new option was added [lazy_load_image_on_click](https://github.com/ctf0/Laravel-Media-Manager/blob/master/src/config/mediaManager.php#L66) to avoid making extra requests to load the images preview, instead the request will only be made when the file box is clicked,  
this is much better/faster for slow connections while also helping making quick edits to the files without waiting for all previews to load.

- only used when `lazy_load_image_on_click` is on, this is more of an enhancement to show what the browser has downloaded b4 and avoid unnecessary requests. 