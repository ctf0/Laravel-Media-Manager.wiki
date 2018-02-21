### First check [How To Use The Manager From A Modal](https://github.com/ctf0/Laravel-Media-Manager/wiki/Use-The-Manager-From-A-Modal).
---


- include the manager partial at the same page where you have your editor
```blade
@include('MediaManager::extras._editor')
```
<br>

> - depends on your editor of choice, the implementation may vary, but here is what you need to do 
>   + have a way to trigger the manager modal button `$('.__Inmodal-editor').click()`
>   + listen for when a file is selected and insert it into your editor `EventHub.listen('file_selected', (path) => {...})`
<br>

- so for example using [tinymce](https://www.tinymce.com/docs/configure/file-image-upload/#example)
```js
tinymce.init({
  // ...
  file_browser_callback(field_name, url, type, win) {
    let field = win.document.getElementById(field_name)
    $('.__Inmodal-editor').click()

    EventHub.listen('file_selected', (path) => {
      if (field) field.value = path
    })
  },

  // (optional) close the manager when pressing "OK"
  init_instance_callback(editor) {
    editor.on('BeforeSetContent', () => {
      $('.__Inmodal-editor-hide').click()
    })
  },
});
```

and thats it 👍 👏 🏆 

<br>

## Note
- for tinymce, the overlay has a very high & crazy `z-index` which would pretty much overlap anything, so to get around that you can use
    ```js
    document.addEventListener('DOMSubtreeModified', () => {
      $('.modal-manager__Inmodal').length > 0
        ? $('#mce-modal-block').css('z-index', 0)
        : $('#mce-modal-block').css('z-index', 10)
    })
    ```