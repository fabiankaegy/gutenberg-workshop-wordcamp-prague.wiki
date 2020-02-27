## Registering the block

The way we register Blocks for the new Editor, is by using a function WordPress provides for us called `registerBlockType()`. This function is a part of the `@wordpress/blocks` package. When you include `wp-blocks` as a dependency when enqueueing your script file in php, you will get access to this function by accessing the global `wp.blocks` element. This will be done automatically when using `@wordpress/script` and the import syntax.

This function takes two arguments. The name of the block, and an object with the block options.

```js

import { registerBlockTypes } from '@wordpress/scripts'

registerBlockType(
    'wordcampprague/card',                      // needs to be in the format namespace/blockname 
    {
        title: 'Card',                          
        icon: 'format-status',                  // you can either pass the name of a WordPress Dashicon as a string or an svg.
        category: 'common',                     // [ common | formatting | layout | widgets | embed ]
        edit: () => ( <h1>Hello Prague!</h1> ), // needs to return markup that will be run in the editor
        save: () => ( <h1>Hello Prague!</h1> ), // needs to return markup that will be saved in the database
    }
)

// Note: A block name can only contain lowercase alphanumeric characters and dashes, and must begin with a letter.
```

