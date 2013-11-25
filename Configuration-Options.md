This plugin supports the following configuration options:

* **svg-enabled:** Whether or not to allow experimental creation of SVG assets _(default: false)_
* **webp-enabled:** Whether or not to allow experimental creation of WEBP assets (only available on Mac OS, currently) _(default: false)_
* **use-smart-scaling:** Use Photoshop's "smart" scaling to scale layer, which (confusingly) means that stroke effects (e.g. rounded rect corners) are *not* scaled. _(default: false)_
* **include-ancestor-masks** Cause exported layer to be clipped by any ancestor masks that are visible _(default: false)_

## Default configuration

```javascript
{
    // ...
    "generator-assets":  { 
        "svg-enabled": false,
        "webp-enabled": false,
        "use-smart-scaling": false,
        "include-ancestor-masks": false
    }
    /// ...
}
```