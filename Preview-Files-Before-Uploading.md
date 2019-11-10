[![1](https://user-images.githubusercontent.com/7388088/68063275-50e8fe80-fd18-11e9-93eb-41be27b0b255.png)](https://user-images.githubusercontent.com/7388088/68063275-50e8fe80-fd18-11e9-93eb-41be27b0b255.png)
[![2](https://user-images.githubusercontent.com/7388088/68063274-50506800-fd18-11e9-857e-2770ee7ff9ee.png)](https://user-images.githubusercontent.com/7388088/68063274-50506800-fd18-11e9-857e-2770ee7ff9ee.png)


this requires [`preview_files_before_upload`](https://github.com/ctf0/Laravel-Media-Manager/blob/fd3cab2ddc8715546e0f2dc4ded12e4f192aac1e/src/config/mediaManager.php#L105) to be enabled, currently supported features

- add more files or remove selected
- add custom attributes ex.focal points

<br>

### # Send Custom Options With Uploaded Files

- we currently support sending
   - focal points (which are calculated from the top left `x:0, y:0`)
   - dimensions `width & height`
   - description
   - extra data

        > ```php
        > // data sample
        >
        > [
        >     'focalPoint' => [
        >         'x' => 45,
        >         'y' => 50,
        >     ],
        >     'dimensions' => [
        >         'w' => 4000,
        >         'h' => 6000,
        >     ],
        >     'description' => 'yolo',
        >     'extra'       => [
        >         0 => [
        >             'name' => 'tag',
        >             'data' => 'awesome',
        >         ],
        >         1 => [
        >             'name' => 'hello',
        >             'data' => 'world',
        >         ],
        >     ],
        > ]
        > ```
