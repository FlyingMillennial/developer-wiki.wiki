Caching is great.  It makes web pages run faster, and who doesn't want that? While the value of improving performance is obvious, there are two bad scenarios that can occur:

1. A client re-requests an asset that hasn't changed
1. A client does NOT re-request an asset that HAS changed

...of the two, the latter is more problematic, as it prevents developers from changing what code their users are executing in the browser.  In the worst cases this can mean developers are unable to get bug fixes and critical functionality to their users in a timely manner.  It's critical, therefore, to use an effective caching strategy that balances these two concerns.

## Heuristic freshness
Basically letting the browser handle it.  In absence of more robust solutions like cache-busting and explicit caching headers, the browser is on its own to determine how long to hold on to a resource.  Typically a browser will look at the `last-modified` header of a response and compare that to the current date to make a determination on whether to re-fetch.  This optimizes NEITHER concern from above and is basically the same as not having a strategy.

## Explicit caching headers + popularity
We can tell the browser explicitly how long to hold on to an asset, whether that's never, ten seconds, ten days, or forever.  Even when we tell the browser to hold on for a long time, the browser still has an internal popularity system that will evict unpopular assets to save space, so we still can't guarantee we're guarding against issue #1, and we're almost guaranteeing that we WILL encounter issue #2 if we set a cache expiration without cache-busting strategies.

## Cache busting
When the content of an asset changes, the name/path combination to that asset changes.  This prevents the browser from ever using a stale version of an asset.  The challenge here is typically operational; many times the teams responsible for static assets don't have the access to update or the skills to modify page responses calling those assets.  Those challenges aside, a combination of explicit cache headers and cache-busting all but eliminate both challenges stated above.

### Why not cache-bust and use headers to cache forever?
Sometimes you might want to modify an asset's response headers without actually changing the asset.  If for whatever reason you wanted to change a caching policy without modifying the actual resource, you'd want to be able to do that, if not immediately, at least on some known time scale.

### ETag
The entity tag (ETag) header further reduces the instance of issue #1 when cache-busting and using medium-term explicit cache headers.  When a resource is requested from a server, the ETag is provided in a `if-none-match` header.  If the server's ETag and the browser's ETag match, the server returns a 304 telling the browser to keep the version it has.