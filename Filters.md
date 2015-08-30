We use a simple text filter scheme to allow the user to select inventory items from a collection. A filter string is a set of individual parts, separated by semicolons. Each part adds a possible option for one of the filter areas. If no filter parts are given for one of the three areas, the filter doesn't require anything specific of items that the filter is applied to. For example, if you don't specify any tiers, all tiers will be allowed. The parts can be one of three types:

## A bucket
"Bucket" is Bungie terminology for the area that an item is put in your inventory, such as a Helmet or a Vehicle. The valid bucket strings that we accept in filters are:

Full Filter  | Alias 1       | Alias 2 | Alias 3
------------ | ------------- | ------- | ------------
`primary`    | `pri`         | `p`
`special`    | `spec`        | `s`     | `secondary`
`heavy`      | `h`
`helmet`     | `helm`
`gauntlet`   | `gauntlets`   | `gaunt`
`chest`      |
`legs`       | `leg`
`class`      |
`vehicle`    | `v`
`ship`       |
`material`   | `materials`   | `mat`
`consumable` | `consumables` | `con`

So, if you wanted to write a filter to select any primary weapons or special weapons, you could use `primary;special` or `p;s`.

## A tier ("rarity")
The tier is the tag that every item in Destiny has that tells you how valuable the item is, such as "rare" or "exotic". We support all of the strings that the game includes, as well as some simple abbreviations:

Full Filter  | Alias 1 | Alias 2
------------ | ------- | -------
`common`     | `c`
`uncommon`   | `unc`   | `u`
`rare`       | `r`
`legendary`  | `l`
`exotic`     | `ex`    | `e`

Using just the tiers, you can specify that you want all legendary or exotic items with the filter `legendary;exotic` or `l;e`. But, it's a pretty common goal to just mark all of the "legendary or higher" ones. This is why we implemented quantifiers that can be tacked on to the end of a tier string: specifying `l+` means "legendary and higher", and `r-` means "rare and lower". These work with all tiers.

## A word (from the name)
If you want to select just a single item or class of similarly named items, you can use a word filter. Start a filter part with a tilde (`~`), and the rest of the part will be considered a search word. These words must match a whole space- or dash-separated word in the item's title. So, you can use the filter part `~token` to find all the items that have the word "token" in them: Token of Identity, Token of Flight, etc.