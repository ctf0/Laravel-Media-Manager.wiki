# Customization

> to change the sidebar location from "right > left" or vise versa

add `__stack-files-reverse` class to the manager [wrapping div](https://github.com/ctf0/Laravel-Media-Manager/blob/master/src/resources/views/_manager.blade.php#L23)

<br>

> to change the toolbar location from "top > bottom" or vise versa

add `__stack-reverse` class to the manager [wrapping div](https://github.com/ctf0/Laravel-Media-Manager/blob/master/src/resources/views/_manager.blade.php#L23) 

---

# Optimization

> if you don't care about the animation for **( loading files / ajax call failed / no files found / no search items found )**

you can simply comment out this line [require('./events')](https://github.com/ctf0/Laravel-Media-Manager/blob/master/src/resources/assets/js/manager.js#L89) & remove [<script src="//cdnjs.cloudflare.com/ajax/libs/bodymovin/..."></script>
](https://github.com/ctf0/Laravel-Media-Manager/blob/master/src/resources/views/_manager.blade.php#L802)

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

> when you change the storage disk

make sure to clear manager local-storage item to avoid errors of previously visited folders which is not available.

<br>

> using the manager with a cloud disk ex.**"Amazon S3"**

sadly that the maximum ajax timeout for both `chrome & firefox` is **1 minute** & believe it or not **Safari** seems to be the only one that respects the timeout we set _**"which is 1 hour"**_.

so this is not an issue related to the manager, but a browser limitation 😞.