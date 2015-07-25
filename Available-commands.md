## General concepts

### Source/destination alias
We use aliases to describe the various containers that items can be in: the vault and your characters. The vault is simple: it is always just called `vault`. The characters each have their own alias that can be configured to any string. If you followed the automatic character initialization, they will each be aliased using their class name: "Hunter", "Titan" or "Warlock". 

### Filters
See the wiki page on [Filters](filters) for more information.

## `mark` command
The `mark` command lets you designate the items that you want to keep with you when switching characters. This is the core concept of this program: you tell it the items that you want _once_, and you can automagically transfer them anywhere at any time. As you mark items, we automatically save them to our config file so that they persist after restarting the app.

The syntax of the `mark` command is as follows:

```
> mark <source alias> <filter>
```

The source alias describes the place where the items you are looking for reside now (as described above), and the filter (also linked to above) filters the items in that location before marking them.

## `unmark` command (aliased to `umark`)
The opposite of the `mark` command. Takes only a single argument, the filter, and unmarks all currently marked items that fit the filter.

## `list` command
Prints a list of items that fit the given conditions with basic info about each. Basic syntax:

```
> list <source alias> <filter>
```

The source alias is the source to search. It can be any of the normal alias locations (characters or "vault"), or "marks" to list all marked items.

This command prints the items in a color-coded ASCII-art table.

## `reset` command
** TODO **

## `move-marks` command
** TODO **

## `calc-glimmer` command
** TODO **

## `update-state` command
Pulls new information from the server. We operate based on local state and update it when we send a request to the server, so **make sure to run this command if you manually move or equip items after starting the app**!

## Configuration
See the [Configuration](configuration) page.