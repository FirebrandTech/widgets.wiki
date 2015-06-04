![](https://github.com/FirebrandTech/widgets/wiki/content-view.png)

## Inline

```html
<fc-content type="page" name="123"></fc-content>
```

* **type** - Type or categorization of the content.  In most cases this will be set to "page"
* **name** - Unique name or id of the content.

## Frames

```html
<div id="my-widget"></div>
<script type="text/javascript" src="//cloud.firebrandtech.com/widgets/js/widgets.js"></script>
<script>
    fcsWidget('my-widget', 'app-name', 'content', {
        lapp: 'linked-app-name',
        type: 'page',
        name: '123',
        manage: 'true',
        liveLink: 'true'
    });
</script>
```