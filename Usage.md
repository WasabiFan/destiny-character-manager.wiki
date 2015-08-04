Our app operates using a set of "designated" items. When you issue the command to transfer your items to a given character, our algorithm transfers all of the targets through the vault and to the destination. it can operate on any situation as long as there is at least one open slot on any of your characters or in the vault.

## General setup

### Step 1: Initializing your membership info
The first thing that you need to get set-up is your membership info. Start the app and run the following commands in its interactive command-line:

```
> config init member <network> <gamertag>
> config init characters
```

Replace the `<network>` in the first command with the name of your console's online network (try `xbl` or `psn`), and the `<gamertag>` with the name that you use on that network. Make sure to get all the capitalization and extra characters correct so that we can find your account.

**Notes:**
- You can include spaces in the gamertag -- it is parsed separately from the space-separated commands.
- We haven't tested this on PlayStation yet. If you try this on PlayStation, please open a new issue and report your findings so that we can fix any issues that you find and update this page.

### Step 2: Adding authentication info
This is where the process gets interesting. Because we need to authenticate with Bungie's services, we need the proper info that only they can generate. We haven't managed to fully automate this yet, but it isn't much of a challenge as long as you are O.K. with using a browser's developer tools.

We have written an automatic loader that reads a HAR file saved from your browser and parses the necessary auth info from that. A HAR file is essentially a log of all network traffic in a single tab that was transmitted or received over a given period.

1. To get the file that we need, open up your favorite browser and navigate to <https://www.bungie.net/en/Legend/Gear>.
  - If the site shows you an image of one of your characters and its gear, you need to log out first using the controls in the upper-right. Once you have logged out, navigate to the aforementioned URL again.
2. Once you are at that page and logged out, open your browser's developer tools (usually the `F12` key).
3. Click on the "Network" tab in the dev tools window (network capture should automatically start when you load this tab).
4. In the loaded website window, use the controls in the upper-right to log-in. Once you authenticate successfully, your character and inventory should appear.
5. Go back to the dev tools window (which should still be open). You should see many entries in the list of captured traffic.
    - If you are in IE or Edge, click the save icon in the upper-left with the tooltip "Export as HAR".
    - If you are in Chrome or Firefox, right-click on any of the network entries and select "Save as HAR with content" or "Save all as HAR" (depending on the browser).
 
  A window asking you to choose a place to save the file should open. You can choose any location, just make sure that you can access it later.
6. Run our console app. Execute the following command, replacing `<path to HAR>` with the fully-qualified path of the HAR file that you just saved (without any quotes):

  ```
  > config load-auth <path to HAR>
  ```

You should now have a working auth configuration. If any errors were printed while following the above instructions, or there was a step that you weren't able to follow, please open a new issue so that we can look into it.

### Step 3: Designating the items that you use
We use a set of predefined "designated items" to decide what to move when you tell us to switch characters. To set up your list of designated items, you have two options:

#### Marking everything in a character's inventory
This is the easiest option. You just set up one of your characters as you would normally use it and then run the following command in our console, substituting `<character>` for the character alias that you have your stuff in:
```
> mark <character> p;s;h;v;con;mat
```

This will mark all items in the primary, special, heavy, vehicle, consumable, and material buckets. You can add or remove buckets from that list, or modify the filter as you wish. If you aren't sure what this command does, read our "Filters" and "Available commands" pages first.

#### Individually designating buckets or specific items
This is similar to the previous method, but instead of doing everything in one shot you can individually mark items. Something like this:
```
> mark p;s;h;l+
> mark v;~timebreaker
> mark mat;con
> umark ~hadronic
```

## Extended usage
The most common action that you will take is moving designated items with the `move-marks` command. If you get new gear, you will also want to mark it using the `mark` command as described above and in our "Available commands" page.