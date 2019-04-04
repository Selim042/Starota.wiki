## About Lua
The Lua module allows server admins to create custom commands and interactions on thier Discord server.  Using `.uploadScript` you can upload both scripts to be executed when a user executes a command as well as a "event handler" script that are executed when Discord4J events are fired.

See [luaExamples](https://github.com/Selim042/Starota/tree/master/luaExamples) for some examples and more information at PR [#1](https://github.com/Selim042/Starota/pull/1).

## Commands

_all sample commands use the default command prefix, `.`_

---
### uploadScript

**Usage**: .uploadScript [event/command/remove]

**Description**: Uploads a Lua script to Starota.

**Category**: Lua

**Module**: Lua

**Required Permission to Use**: ADMINISTRATOR

**Requried Channel Permissions to Use**:
 - SEND_MESSAGES
---
