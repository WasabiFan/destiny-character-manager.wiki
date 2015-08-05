## Overview
Our app connects to the Destiny services using API endpoints that were reverse-engineered from Bungie's official character management page. We use a combination of JSON GETs, JSON POSTs, and HTML requests to read information and transfer items.

The HTML endpoints serve pre-rendered HTML that we parse for our framework. Although we do have to load and parse this HTML (using [Cheerio](https://github.com/cheeriojs/cheerio)), everything is in plain HTML from the start so we don't have to load a whole DOM, so it's fairly efficient. The largest bottleneck in our system is Bungie's throttling limits, but those are only momentary (no more that one request per second, as far as we can tell) so they don't present a problem. When we are throttled by their service, we wait a few hundred milliseconds and retry. 

We currently use the HTML parsing strategy because it was initially simpler than attempting to add more JSON endpoints, and we weren't quite sure how the extra JSON ones worked. We are hoping to fully switch over to JSON loading soon.

## Terminology

### Tiers
"tier" is the term that is used in Bungie's JavaScript to denote how valuable an item is, such as "Exotic" and "Rare". It seems like everywhere that this concept is described in an "official" capacity (anywhere that their marketing team gets control over) they call it "Rarity" instead, but we decided that using "rarity" to describe a set of options where one of which is "rare" seemed wrong -- so we went with the easier-to-type "tier".

### Buckets
"Bucket" is Bungie terminology for the area that an item is put in your inventory, such as a Helmet or a Vehicle. We use the same names in our code as they do, but have some extra buckets that they don't explicitly define (such as the vault buckets).

## JSON Endpoints
Bungie has created JSON endpoints for programmatic access, intended for use by their pages. We send requests to the same endpoints, so it looks the same as moving an item using their page from their end.

Here's a list of Bungie's JSON endpoints from another library (that we use for some of our operations): https://github.com/waltfy/destiny/blob/develop/src/endpoints.js.

**TODO:** Add table here instead of link

## HTML Endpoints
**TODO**