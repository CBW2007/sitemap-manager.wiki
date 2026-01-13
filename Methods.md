## (class) `SitemapManager`

### `constructor(options: Options)`

**Arguments:**

| name | type | required | description | tips |
| :-: | :-: | :-: | - | - |
| options | [Options](Types.md#options) | Y | Constructor options. | |

**Description:**

Creates a new sitemap manager instance.

Notes:

- `options.siteURL` is required.
- `options.outDir` defaults to `./public`.
- `options.pathPrefix` defaults to `''`.

### `addUrl(category: string, url: UrlObj[] | UrlObj): void`

**Arguments:**

| name | type | required | description | tips |
| :-: | :-: | :-: | - | - |
| category | string | Y | Category name used to group URLs into `sitemap-<category>.xml`. | |
| url | [UrlObj](Types.md#urlobj) \| [UrlObj[]](Types.md#urlobj) | Y | One URL object or an array of them. | |

**Returns:**

None

**Description:**

Adds one or more URLs into the given category.

Notes:

- URLs are de-duplicated globally by `loc.toString()`.
- Duplicate URLs trigger `hooks.warningHandler` and are skipped.
- Calling `addUrl()` after `finish()` throws.

### `finish(): Promise<void>`

**Arguments:**

None

**Returns:**

`Promise<void>`

**Description:**

Finalizes the lifecycle and writes sitemap files via `hooks.fileHandler`.

It writes:

- `sitemap.xml` (index)
- `sitemap-<category>.xml` (one per category)
- `sitemap.xsl`

Calling `finish()` more than once rejects.
