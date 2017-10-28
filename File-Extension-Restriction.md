incase you want to hide some files from the manager.
> **This is not** the same as the global file ignore pattern in the config, instead it's made so you can dynamically hide files from the end user.

so same as **Folder Restriction**, you will pass a param with the extensions you want to restrict/hide

```blade
@include('MediaManager::_partial', ['ext'=>['svg']])

// or with path restriction too
@include('MediaManager::_partial', ['path'=>'users/admin/pdfs', 'ext'=>['svg']])
```

\\\ **Note** that the passed param have to be an `array` of items <u>not</u> a string.