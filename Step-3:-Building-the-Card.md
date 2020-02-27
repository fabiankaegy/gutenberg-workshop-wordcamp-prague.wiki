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
                    }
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

### Toolbar

## Inner Blocks
