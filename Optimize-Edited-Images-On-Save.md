> Starting from **v2.5.0**, we now have a full image editor that can **"crop, zoom, flip, rotate"**, pretty much everything [cropperjs](https://fengyuanchen.github.io/photo-editor/) offers.

however if you use any of the image optimizers that runs on the uploaded files you will surely miss that option as it's not possible to apply to the editor result but gladly there is a way around that.

for example using [https://github.com/spatie/laravel-image-optimizer](https://github.com/spatie/laravel-image-optimizer) we can run the optimization on the fly through an event like so

```php
Event::listen('MMFileCropped', function ($file_path) {
    app(\Spatie\ImageOptimizer\OptimizerChain::class)->optimize($file_path);
});
```

so every time you save an image 
- we first save it to disk
- then optimize it

and that's it💥 💪 

## Notes

- we dont apply the changes directly to the original image, instead you will always get a new one with the same name + a random one to keep it unique.

- gif cropping sadly is not supported 😢 https://github.com/fengyuanchen/cropperjs/issues/45