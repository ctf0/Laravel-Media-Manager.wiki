> if you don't care about the animation for **( loading files, ajax fail, no files found, no search items found )**

you can simply comment out this line 
https://github.com/ctf0/Laravel-Media-Manager/blob/14467f8eadce65e78a3dca678bfd852381a4cd68/src/resources/assets/js/manager.js#L81

and remove https://github.com/ctf0/Laravel-Media-Manager/blob/14467f8eadce65e78a3dca678bfd852381a4cd68/src/resources/views/_manager.blade.php#L760

> if you don't care about the number animation

you can remove any element with `bounty` tag and use the inner value directly, ex.
```vue
// before
<bounty :value="allItemsCount"></bounty>

// after
@{{ allItemsCount }}