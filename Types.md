## Type Alias

### WarningHandler

**Description:** Called to throw warnings.

**Value:** `(msg: string) => void`

### FileHandler

**Description:** Called to write files.

**Value:** `(file: string, data: string) => void`

## Interfaces

### HookSet

A set of hooks.

|item|type|required|description|tips|
|:-:|:-:|:-:|-|-|
|warningHandler|[`WarningHandler`](https://github.com/CBW2007/sitemap-manager/wiki/Types#warninghandler)|N|Called to throw warnings.||
|fileHandler|[`FileHandler`](https://github.com/CBW2007/sitemap-manager/wiki/Types#filehandler)|N|Called to write files.||

### Options

An object contains your options.

|item|type|required|description|tips|
|:-:|:-:|:-:|-|-|
|outDir|string|N|The directory where you want to place the artifact.|The default is "public".|
|siteUrl|string|Y|The domain of your site.||
|pathPrefix|string|N|The site prefix of your site.|e.g. If the root of your site is `example.com/abc`, then the prefix would be `abc`. If the root of your site is `example.com/`, then the prefix would be ` `(none).|
|hooks|[`HookSet`](https://github.com/CBW2007/sitemap-manager/wiki/Types#hookset)|N|Contains your hooks.||

### FullOptions

An object contains all of the options.

|item|type|required|description|tips|
|:-:|:-:|:-:|-|-|
|outDir|`string`|Y|||
|siteUrl|`string`|Y|||
|pathPrefix|`string`|Y|||
|hooks|[`HookSet`](https://github.com/CBW2007/sitemap-manager/wiki/Types#hookset)|Y|||

### UrlObj

An Object to "describe" a piece of url. See <https://www.sitemaps.org/protocol.html#xmlTagDefinitions> for detailed meaning.

|item|type|required|description|tips|
|:-:|:-:|:-:|-|-|
|loc|`string` \| `URL`|Y|Literal meaning|It might be like `protocol :// hostname[:port] / path / [;parameters][?query]#fragment`."[]" means optional|
|lastmod|`string` \| `Date`|N|The time of the last Modification.|If it is a string, it must be able to be parsed by [The WHATWG URL API](https://nodejs.org/dist/latest-v14.x/docs/api/url.html#url_the_whatwg_url_api).|
|changefreq|`string` \| `number`|N|How often the page changes.|If it is a string, see <https://www.sitemaps.org/protocol.html#xmlTagDefinitions>->`<changefreq>`. If it is a number, the larger it is, the more often the page changes.|
|priority|`number`|N|How important is the page.|Valid values range from 0.0 to 1.0.|