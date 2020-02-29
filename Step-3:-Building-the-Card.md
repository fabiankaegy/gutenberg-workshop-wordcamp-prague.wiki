Now that we have our title editable we want to go ahead and add the other elements of the card to it. 

## General Markup changes
Our card should have a html sructure that looks like this when we are done:

```html
<div class="wp-block-wordcamppargue-card">
    <div class="card-header">
        <h3>...</h3>
    </div>
    <div class="card-media">
        <img src="..." alt="..." />
    </div>
    <div class="card-body">
        ... some content
    </div>
</div>
```

So lets combine that with what we already have, by putting the `RichText` inside the `card-header` div:
```js
edit: ( props ) => {
    const { className, attributes: { title }, setAttributes } = props;

    return ( 
        <div className={ className } >
            <div className="card-header" >
                <RichText 
                    value={ title }
                    tagName="h3"
                    placeholder="Card Title"
                    onChange={ ( newTitle ) => { 
                        setAttributes( { title: newTitle } ) 
                    } }
                />
            </div>
            <div className="card-media">
            </div>
            <div className="card-body">
            </div>
        </div>
     );
}, 
save: ( props ) => {
    const { className, attributes: { title } } = props;

    return ( 
        <div className={ className } >
            <div className="card-header" >
                <RichText.Content 
                    value={ title }
                    tagName="h3"
                />
            </div>
            <div className="card-media">
            </div>
            <div className="card-body">
            </div>
        </div>
    );
}
```

## Image
Theere are several ways of getting images into a block. One of our favorites, that is also being used in blocks like the `core/image` is using the `<MediaPlaceholder>` component. This Component also it part of the `@wordpress/block-editor` package. 

It privides us with a Placeholder UI with buttons to upload a new image or to open the media picker. 

To use it we just need to pass some props to the compnent: 

```js
<MediaPlaceholder 
    allowedTypes={ [ 'image' ] }
    multiple={ false }
    labels={ { title: "Card Image" } }
    onSelect={ ( newImage ) => setAttributes( { image: newImage } ) }
/>
```

To integrate that into our block we need to add `image` to our attributes and then we can put the `MediaPlaceholder` inside the `card-media` div inside the edit function.

```js
attributes: {
    title: {
        type: 'string'
    },
    image: {
        type: 'object'
    }
}
```

```js
edit: ( props ) => {
    const { className, attributes: { title }, setAttributes } = props;

    return ( 
        <div className={ className } >
            <div className="card-header" >
                <RichText 
                    value={ title }
                    tagName="h3"
                    placeholder="Card Title"
                    onChange={ ( newTitle ) => { 
                        setAttributes( { title: newTitle } ) 
                    }
                />
            </div>
            <div className="card-media">
                <MediaPlaceholder 
                    allowedTypes={ [ 'image' ] }
                    multiple={ false }
                    labels={ { title: "Card Image" } }
                    onSelect={ ( newImage ) => setAttributes( { image: newImage } ) }
                />
            </div>
            <div className="card-body">
            </div>
        </div>
     );
}, 
```

But with this we are not jet using the image. Only allowing the user to set one. In order for us to use it, we can access the image attribute we created. One thing to keep in mind though, is that the image may not jet be set when we need to access it. So we should also have a conditional in there. 

There are two ways to write conditionals inline in jsx. `condition && output` for if statements and `condition ? output when true : output when false`.

In our case it would make sense to display the placeholder only when there is no image set. 

```js
edit: ( props ) => {
    const { className, attributes: { title, image }, setAttributes } = props;

    return ( 
        <div className={ className } >
            <div className="card-header" >
                <RichText 
                    value={ title }
                    tagName="h3"
                    placeholder="Card Title"
                    onChange={ ( newTitle ) => { 
                        setAttributes( { title: newTitle } ) 
                    }
                />
            </div>
            <div className="card-media">
                { image && image.url ? (
                    <img src={ image.url } alt={ image.alt }>
                ) : (
                    <MediaPlaceholder 
                        allowedTypes={ [ 'image' ] }
                        multiple={ false }
                        labels={ { title: "Card Image" } }
                        onSelect={ ( newImage ) => setAttributes( { image: newImage } ) }
                    />
                ) }
            </div>
            <div className="card-body">
            </div>
        </div>
     );
}, 
```

we need to write the conditional like this becasue we first need to check wether `image` is defined, before we can check wether `image.url` is defined. Otherwise we would be getting an error. 

Finally we can also add the `<img>` to our `save` function. Here we can wrap the entire `card-media` div inside the conditional because we only want that to be output when an image is present.
```js
save: ( props ) => {
    const { className, attributes: { title } } = props;

    return ( 
        <div className={ className } >
            <div className="card-header" >
                <RichText.Content 
                    value={ title }
                    tagName="h3"
                />
            </div>
            { image && image.url && (
                <div className="card-media">
                    <img src={ image.url } alt={ image.alt }>
                </div>
            ) }
            <div className="card-body">
            </div>
        </div>
    );
}
```

### Toolbar
The problem we are facing now, is that there is no way for us to edit the image after we selected it. 

Thats where areas like the toolbar are very handy to show settings like that.

To use the Toolbar we will need a couple of components. 
- `Toolbar` and `ToolbarButton` from `@wordpress/components`
- `BlockControls` and `MediaUpload` from `@wordpress/block-editor`


The `Toolbar` and `BlockControls` are components that allow us to put components into different spots on the page. You can think of them as being Potals or Slots you can put stuff in. 

I also like the comparrison with hooks in WordPress. 

So when we add a `ToolbarButton` to inside the `BlockContols` `Toolbar` it will be rendered there.

```js
<BlockControls>
    <Toolbar>
        ...
    </Toolbar>
</BlockControls>
```

## Inner Blocks
