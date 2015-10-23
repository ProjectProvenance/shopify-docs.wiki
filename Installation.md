
1. Open up your shopify admin interface at 

    ```
    https://<shopname>.myshopify.com/admin/themes
    ```

    select "Customize Theme" -> "Theme Options" -> "Edit HTML/CSS"

2. In the Folder "Assets", open **scripts.js.liquid** for editing

3. add following code to the file and save, then reload page.

```javascript
  //PROVENANCE
  (function(hookEl, findSlugEl){

    //search dom and check preconditions
    var slugRegEx = /.*\/stories\/([\w-]*)/,
      el = $(findSlugEl).find("[href*='provenance.org']")[0],
      slug = (el)?$(el).attr('href').match(slugRegEx)[1]:undefined;
    if (!slug || $(hookEl).length===0)
      return;

    //insert new element
    var newEl = $('<div class="section provenance-StoryCard" data-slug="'+slug+'"></div>');
    newEl.insertAfter(hookEl);

    //load javascript
    $.getScript('//drj5wi2x4lz96.cloudfront.net/js/prov.min.js');

    //remove data element
    $(el.parentNode).remove();

  })('div.space-under', 'div.product-description');
```