# Changesets

## **Mar 1, 2015**
### [Multi-protocol support implementation](https://github.com/Zoey76/L2J_LoginServer/commit/379e27313faa9421b9f99b18d9f1db5a9c49ea00)

Added Protocol.properties to keep allowed protocols unhardcoded.

Fixed a security vulnerability where the Login Server sent to the Game Server which protocol was running.

By default all protocols will be supported, including for Game Server versions not yet implemented by L2J.

It's possible to allow selected Game Server versions.

***

### [L2J Login Server rework](https://github.com/Zoey76/L2J_LoginServer/commit/e6821a4e1dd325f36651565645a1f51633878670)

This changeset is about removing Javolution dependence from Login Server.

The XML parsing is unified with IXmlReader interface and code is greatly reduced.

The laters version of MMOCore is included.
