# Customization

> to change the sidebar location from "right > left" or vise versa

add `__stack-files-reverse` class to the manager [wrapping div](https://github.com/ctf0/Laravel-Media-Manager/blob/master/src/resources/views/_manager.blade.php#L38)

<br>

> to change the breadcrumb bar location from "top > bottom" or vise versa

add `__stack-reverse` class to the manager [wrapping div](https://github.com/ctf0/Laravel-Media-Manager/blob/master/src/resources/views/_manager.blade.php#L38) 

<br>
<br>

# Optimization

> if you don't care about the animation for **( loading files / ajax call failed / no files found / no search items found )**

you can simply comment out this line [events](https://github.com/ctf0/Laravel-Media-Manager/blob/master/src/resources/assets/js/manager.js#L53) & remove [bodymovin](https://github.com/ctf0/Laravel-Media-Manager/blob/master/src/resources/views/_manager.blade.php#L1133)

<br>

> if you don't care about the numbers animation

inside [_manager.blade.php](https://github.com/ctf0/Laravel-Media-Manager/blob/master/src/resources/views/_manager.blade.php), remove any element with `bounty` tag and use the inner value directly, ex.
```vue
// before
<bounty :value="allItemsCount" />

// after
@{{ allItemsCount }}
```

<br>

> to keep the package as small as possible, the upload panel bg "patterns" folder now have only one image

other images are moved to [patterns branch](https://github.com/ctf0/Laravel-Media-Manager/tree/patterns).

you can also download & add as many more as you want to your setup inside _**"public/assets/vendor/MediaManager/patterns"**_ and the manager will pick them up.

<br>

> when changing the storage disk

make sure to clear both `local storage & IndexedDb` in the browser storage to avoid errors of previously visited folders which won't be available. **"long pressing the manager refresh button does that for you"**

<br>

> when using the manager with a cloud storage

you may get a timeout because of `nginx/apache` execution time which max to **30 seconds**, so to avoid that make sure to change the timeout value to something like `300` which is equal to 5 mins, or more if your connection is slow.

<br>

> #### starting from `v2.4.0`, any call to the server will be cached
> ***from `v3.0.0` cache will be auto invalidated which also work as a garbage collector for the db***

this means that files loading could be 5x-10x faster than without the cache, so even for those with slow connection you still get a frustration-free experience 💪💥🚀.

note that when removing a folder with nested folders, those nested folders cache doesnt get cleared right away instead its left for the garbage-collector to take care of it.

<br>

> text selection

hammerjs disable this https://hammerjs.github.io/tips/ but if you still need it, then go to the `<v-touch>` tag & change it to
```html
<v-touch :options="{cssProps: {userSelectString: true }} 
```

<br>

> #### image lazy loading

in `v2.5.3` a new option was added [lazy_load_image_on_click](https://github.com/ctf0/Laravel-Media-Manager/blob/master/src/config/mediaManager.php#L66) to avoid making extra requests to load the images preview, instead the request will only be made when the file box is clicked,  
this is much better/faster for slow connections while also helping making quick edits to the files without waiting for all previews to load.