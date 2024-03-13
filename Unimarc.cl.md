# Ad Tag
1. Configurar tag en el \<HEAD>

```html
 <script type="text/javascript">
    //create empty apntag object if it doesn't exist
    var apntag = apntag || {};
    //create a queue on the apntag object        
    apntag.anq = apntag.anq || [];
        
        //load ast.js - async
    (function() {
       var d = document, e = d.createElement('script'), p = d.getElementsByTagName('head')[0];
       e.type = 'text/javascript';  e.async = true;
       e.src = '//acdn.adnxs.com/ast/ast.js';
       p.insertBefore(e, p.firstChild);
    })();
    //push commands to loading queue, to allow for async loading
    apntag.anq.push(function() {
        //set global page options
        apntag.setPageOpts({
            member: 7603, // Minga Digital Seat ID.
            keywords: {
                'categoryId': 351, // Id categoria en Unimarc.cl
                'categoryName': ['lacteos', 'huevos', 'refigerados'] // Nombre(s) categoria en Unimarc.cl
            }
        });
        //define ad tags
        apntag.defineTag({
            tagId: 32148239, // Unimarc.cl
            sizes: [[1, 1]],
            targetId: 'minad_slot_32148239',
            allowedFormats: ['native'],
            native: {
                title: { required: false },
                body: { required: true },
                image: { required: true },
                sponsoredBy: { required: true },
                cta: { required: true }

            },
        });
        //start loading tags
        apntag.loadTags();
        apntag.onEvent('adAvailable', window.rmadRenderAd); // <- Reemplazar con función propia
    });
</script>
```
2. Renderizar ad y disparar trackers en el \<BODY>:

```html
<script>
    apntag.onEvent('adAvailable', function(tag) {
        const native = tag.native;

        // render the native assets with this template
        document.getElementById('minad_slot_32148239').innerHTML = `
        <div class="sponsored-post">
            <div class="thumbnail" style="background-image: url(${native.image && native.image.url});"></div>
            <div class="content">
                <h1><a href="${native.clickUrl}" target="_blank">${native.title}</a></h1>
                <p>${native.body}</p>
                <div class="attribution">${native.sponsoredBy}</div>
            </div>
        </div>
        `;

        apntag.fireImpressionTrackers(tag);
        apntag.attachClickTrackers(tag, 'minad_slot_32148239');
    });
</script>

<!-- in page body -->
<div id="minad_slot_32148239">
    <script type="text/javascript">
        apntag.anq.push(function() {
            apntag.showTag('minad_slot_32148239t');
        });
    </script>
</div>
```