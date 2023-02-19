# Permission Handling
_Modmail-viewer_ bases permissions off of your modmail bot user level permissions. Anyone set to supporter or above is able to view most pages. Anyone set to "regular" or not present will bot be able to authenticate. 

Some endpoints (most API endpoints) require at least admin level permissions. Most of these endpoints do not function when authentication is disabled to prevent easy abuse by third parties.

Currently, the bot does not support role level permissions. This is planned to be added in the future, see #35