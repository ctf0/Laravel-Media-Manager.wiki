# Manager Order

> to change the sidebar location from "right > left" or vise versa

add `__stack-files-reverse` class to the manager [wrapping div](https://github.com/ctf0/Laravel-Media-Manager/blob/14467f8eadce65e78a3dca678bfd852381a4cd68/src/resources/views/_manager.blade.php#L23)

<br>

> to change the toolbar location from "top > bottom" or vise versa

add `__stack-reverse` class to the manager [wrapping div](https://github.com/ctf0/Laravel-Media-Manager/blob/14467f8eadce65e78a3dca678bfd852381a4cd68/src/resources/views/_manager.blade.php#L23) 

<br>

---

<br>

# Optimization

> if you don't care about the animation for **( loading files / ajax call failed / no files found / no search items found )**

you can simply comment out this line [require('./events')](https://github.com/ctf0/Laravel-Media-Manager/blob/14467f8eadce65e78a3dca678bfd852381a4cd68/src/resources/assets/js/manager.js#L81) & remove [<script src="//cdnjs.cloudflare.com/ajax/libs/bodymovin/..."></script>
](https://github.com/ctf0/Laravel-Media-Manager/blob/14467f8eadce65e78a3dca678bfd852381a4cd68/src/resources/views/_manager.blade.php#L760)

<br>

> if you don't care about the numbers animation

inside [_manager.blade.php](https://github.com/ctf0/Laravel-Media-Manager/blob/master/src/resources/views/_manager.blade.php), remove any element with `bounty` tag and use the inner value directly, ex.
```vue
// before
<bounty :value="allItemsCount"></bounty>

// after
@{{ allItemsCount }}