## Object Types

### Options

An object contains your options.

|item|type|required|description|tips|
|:-:|:-:|:-:|-|-|
|outDir|string|N|The directory where you want to place the artifact.|The default is "public".|
|siteUrl|string|Y|The domain of your site.||
|pathPrefix|string|N|The site prefix of your site.|e.g. If the root of your site is `example.com/abc`, then the prefix would be `abc`. If the root of your site is `example.com/`, then the prefix would be ` `(none).|

### UrlObj

An Object to "describe" a piece of url. See <https://www.sitemaps.org/protocol.html#xmlTagDefinitions> for detailed meaning.

|item|type|required|description|tips|
|:-:|:-:|:-:|-|-|
|loc|string \| URL|Y|Literal meaning|It might be like `protocol :// hostname[:port] / path / [;parameters][?query]#fragment`."[]" means optional|
|lastmod|string \| Date|N|The time of the last Modification.|If it is a string, it must be able to be parsed by [The WHATWG URL API](https://nodejs.org/dist/latest-v14.x/docs/api/url.html#url_the_whatwg_url_api).|
|changefreq|string \| number|N|How frequently the page is likely to change.|If it is a string, see <https://www.sitemaps.org/protocol.html#xmlTagDefinitions>->`<changefreq>`. If it is a number, the larger it is, the most often the page changes.|
|priority|number|N|How important is the page.|Valid values range from 0.0 to 1.0.|