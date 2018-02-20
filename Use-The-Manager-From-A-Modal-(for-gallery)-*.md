### Example

- migration
```php
$table->string('gallery')->nullable();
```

- controller
```php
$post    = Post::find($id);
$disk    = app('filesystem')->disk(config('mediaManager.storage_disk'));
$gallery = collect($disk->files($post->gallery))->map(function ($item) use ($disk) {
    return $disk->url($item);
})->toArray();

return view('posts.show', compact('post', 'gallery'));
```

- view
```blade
@foreach ($gallery as $img)
    <img src="{{ $img }}">
@endforeach
```