this requires `preview_files_before_upload` to be enabled, currently supported features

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
        >         'x' => 27,
        >         'y' => 65,
        >     ],
        >     'dimensions' => [
        >         'w' => 800,
        >         'h' => 600,
        >     ],
        >     'description' => 'yolo',
        >     'extra'       => [
        >         0 => [
        >             'name' => 'hello',
        >             'data' => 'there',
        >         ],
        >     ],
        > ]
        > ```
