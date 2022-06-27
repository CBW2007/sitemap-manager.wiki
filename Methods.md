## (class) `SitemapManager`

### `constructor (options: Options)`

**Arguments:**

|name|type|required|description|tips|
|:-:|:-:|:-:|-|-|
|options|[`Options`](https://github.com/CBW2007/sitemap-manager/wiki/Types#options)|Y|Put options here.||

**Description:**
Init sitemap manager.

### `addUrl (category: string, url: UrlObj[] | UrlObj): void`

**Arguments:**
|name|type|required|description|tips|
|:-:|:-:|:-:|-|-|
|category|string|Y|Which category does the urls belong to.||
|url|`Array<`[`UrlObj`](https://github.com/CBW2007/sitemap-manager/wiki/Types#urlobj)`>` \| [`UrlObj`](https://github.com/CBW2007/sitemap-manager/wiki/Types#urlobj)|Y||Can be an array of urls or a single url.|

**Returns:**
None

**Description:**
Init sitemap manager.

### `finish (): Promise<void>`

**Arguments:**
None

**Returns:**
None

**Description:**
Called after ALL the urls have been added.
