> Starting from **v2.5.0**, we now have a full image editor that can **"crop, zoom, flip, rotate"**, pretty much everything [cropperjs](https://fengyuanchen.github.io/photo-editor/) offers + almost all of the filters [camanjs](https://github.com/meltingice/CamanJS) have.

## Optimize Edited Images On Save

if you use any of the image optimizers that runs on the uploaded files you will surely miss that option as it's not possible to have the same over the editor result but gladly there is a way around that.

for example using [spatie/laravel-image-optimizer](https://github.com/spatie/laravel-image-optimizer) we can run the optimization on the fly through an event like so

```php
// doesnt work with cloud disk 
// https://github.com/spatie/laravel-image-optimizer/issues/40#issuecomment-356862905

Event::listen('MMFileCropped', function ($file_path) {
    app(\Spatie\ImageOptimizer\OptimizerChain::class)->optimize($file_path);
});
```

so every time you save an image 
- it gets saved to disk
- then it gets optimized 💥 💪

## Notes

- we don't apply the changes directly to the original image, instead you will get a new file with the same name + a random one to keep it unique.

- gif cropping is not supported https://github.com/fengyuanchen/cropperjs/issues/45 😢

- i don't know how to apply the filters as in the [camanjs example](http://camanjs.com/examples/), so any help is appreciated.

- for CamanJs npm package to work we will need to install a couple of dependencies & even including the downloaded file directly will give the same errors, so for now we have to stick to the cdn.

- lastly, if anyone knows a better alternative for CamanJs which seems abandoned, PR is welcome or open a ticket with an implementation demo and i will add it. 