# Preload


Use `am_preload` for preloading assets of any [supported type](https://developer.mozilla.org/en-US/docs/Web/HTML/Preloading_content#What_types_of_content_can_be_preloaded).

```php
// `as` and `mime_type` options will be automatically added for CSS, but are included here for clarity.
am_preload(
  [
    'handle'    => 'preload-styles',
    'src'       => 'css/styles.css',
    'condition' => 'global',
    'version'   => '1.0.0',
    'as'        => 'style'
    'mime_type' => 'text/css',
  ]
);
```

Result:

```html
<link rel="preload" href="http://client/css/test.css?ver=1.0.0" class="wp-asset-manager preload-styles" as="style" media="all" type="text/css" />
```

The `am_preload` function patches the `as` and `mime_type` option values for common use-cases (CSS, JavaScript and WOFF2 fonts), but will throw an error if the `as` option is missing for any other file type.

From [the spec](https://www.w3.org/TR/preload/#as-attribute):
> The [as] attribute is necessary to guarantee correct prioritization, request matching, application of the correct Content Security Policy policy, and setting of the appropriate `Accept` request header.

This function will also automatically add the `crossorigin` attribute for fonts, which [is required](https://drafts.csswg.org/css-fonts/#font-fetching-requirements) when preloading fonts, even if they're not actually cross-origin requests.

## Preload Options

| Name          | Description                                                        | Required    | Default     |
|:--------------|:-------------------------------------------------------------------|:-----------:|:-----------:|
| `handle`      | The handle for the asset                                           | •           |             |
| `src`         | The URI for the asset                                              | •           |             |
| `condition`   | The condition for which this asset should load                     |             | `'global'`  |
| `version`     | The asset version                                                  |             | `'1.0.0'`   |
| `as`          | The `as` attribute's value ([info][preload-types])                 | •           |             |
| `mime_type`   | The `type` attribute's value ([info][mime-types])                  | •           |             |
| `media`       | The media attribute value used to conditionally preload the asset  |             | `'all'`     |


[preload-types]: https://developer.mozilla.org/en-US/docs/Web/HTML/Preloading_content#What_types_of_content_can_be_preloaded
[mime-types]: https://developer.mozilla.org/en-US/docs/Web/HTTP/Basics_of_HTTP/MIME_types/Common_types
