- before
```blade
<script>
    const media_root_url = {!! json_encode(config('mediaManager.root_url')) !!}
    const warningClass = 'is-warning'
    const errorClass = 'is-danger'
</script>
```

- after (using [LaravelLocalization](https://github.com/mcamara/laravel-localization))
```blade
@php
    $local = LaravelLocalization::getCurrentLocale() == LaravelLocalization::getDefaultLocale() && LaravelLocalization::hideDefaultLocaleInURL()
    ? '' : '/'.LaravelLocalization::getCurrentLocale();
@endphp

<script>
    const media_root_url = {!! json_encode($local.config('mediaManager.root_url')) !!}
    const warningClass = 'is-warning'
    const errorClass = 'is-danger'
</script>
```