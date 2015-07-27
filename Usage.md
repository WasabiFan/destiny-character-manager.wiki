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
- We haven't tested this on PlayStation yet. If you try this, please open a new issue and report your findings so that we can fix any issues that you find and update this page.

### Step 2: Adding authentication info
This is where the process gets interesting. Because we need to authenticate with Bungie's services, we need the proper info that only they can generate. We haven't managed to automate this yet, but it isn't much of a challenge as long as you are O.K. with using a browser's developer tools.

**TODO**
