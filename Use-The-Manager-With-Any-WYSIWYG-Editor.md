### it turned out to be much easier than i thought, so here is what you need to do.
<br>

- include the manager partial at the same page where you have your editor
```blade
@include('MediaManager::_editor')
```
<br>

> - depends on your editor of choice, the implementation may vary, but here is what you need to do 
>   + have a way to trigger the toggle button for the manager modal `$('.__Inmodal-editor').click()`
>   + listen for when a file is selected and insert it into your editor `EventHub.listen('file_selected', (path) => {...})`
<br>

- so for example using [tinymce](https://www.tinymce.com/docs/configure/file-image-upload/#example)
```js
tinymce.init({
  // ...
  file_browser_callback(field_name, url, type, win) {
      $('.__Inmodal-editor').click()
      EventHub.listen('file_selected', (path) => {
          win.document.getElementById(field_name).value = path
      })
  }
});

// or globally
tinymce.overrideDefaults({
  // ...
  file_browser_callback(field_name, url, type, win) {
      $('.__Inmodal-editor').click()
      EventHub.listen('file_selected', (path) => {
          win.document.getElementById(field_name).value = path
      })
  }
});
```

and thats it 👍 👏 🏆 