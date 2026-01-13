## Type Alias

### WarningHandler

**Description:** Called when the library wants to report a warning.

The default implementation throws an `Error`, so warnings are fatal unless you override it.

**Value:** `(msg: string) => void`

### FileHandler

**Description:** Called to write files.

**Value:** `(file: string, data: string) => void`

## Interfaces

### HookSet

A set of hooks.

| item | type | required | description | tips |
| :-: | :-: | :-: | - | - |
| warningHandler | [WarningHandler](Types.md#warninghandler) | N | Handles warnings (duplicates, invalid `changefreq`, invalid `priority`, etc.). | Default throws. |
| fileHandler | [FileHandler](Types.md#filehandler) | N | Writes generated files. | Default is `fs.writeFileSync`. |

### Options

An object contains your options.

| item | type | required | description | tips |
| :-: | :-: | :-: | - | - |
| outDir | string | N | Output directory for generated files. | Default is `./public`. |
| siteURL | string | Y | The base URL of your site (used to build sitemap `<loc>` for sitemap files). | Example: `https://example.com/` |
| pathPrefix | string | N | Path prefix used when generating sitemap file URLs in `sitemap.xml`. | Example: if your site root is `https://example.com/abc/`, use `abc`. |
| hooks | [HookSet](Types.md#hookset) | N | Lifecycle hooks. | |

### FullOptions

An object contains all of the options (after defaults are applied).

| item | type | required | description | tips |
| :-: | :-: | :-: | - | - |
| outDir | `string` | Y | | |
| siteURL | `string` | Y | | |
| pathPrefix | `string` | Y | | |
| hooks | [HookSet](Types.md#hookset) | Y | | |

### UrlObj

An object to describe a URL entry. See <https://www.sitemaps.org/protocol.html#xmlTagDefinitions> for detailed meaning.

| item | type | required | description | tips |
| :-: | :-: | :-: | - | - |
| loc | `string` \| `URL` | Y | The page URL. | |
| lastmod | `string` \| `Date` | N | Last modification time. | If it is a string, it should be parseable by `new Date(...)`. |
| changefreq | `"never" \| "yearly" \| "monthly" \| "weekly" \| "daily" \| "hourly" \| "always" \| 1 \| 2 \| 3 \| 4 \| 5 \| 6 \| 7` | N | How often the page changes. | If it is a number, it maps to the string values in order (1 -> `never`, 7 -> `always`). |
| priority | `number` | N | URL priority. | Valid values range from 0.0 to 1.0. |
