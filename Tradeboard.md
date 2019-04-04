## About Tradeboard
The tradeboard allows users to list Pokemon they are either looking for or would like to get in a trade.  When posting a trade, you can specify if the Pokemon is shiny (if released), has legacy moves, or a specific form (Kanotian vs Alolan, sunny vs rainy vs snowy vs normal Castform, etc) as well as genders.

If the poster of the trade has their trainer code on their profile, it will also be displayed on the trade.

![Trade](http://assets.myles-selim.us/starota/wiki/trade.png)

## Commands

_all sample commands use the default command prefix, `.`_

---
### tradeboardHelp

**Usage**: .tradeboardHelp

**Description**: Displays tradeboard help information.

**Aliases**: _tradeHelp_

**Category**: Tradeboard

**Module**: Tradeboard

**Requried Channel Permissions to Use**:
 - SEND_MESSAGES
 - EMBED_LINKS
---
### forTrade

**Usage**: .forTrade [pokemon] <form> <shiny> <gender>

**Description**: Posts the given Pokemon up for trade.

**Category**: Tradeboard

**Module**: Tradeboard

**Requried Channel Permissions to Use**:
 - SEND_MESSAGES
 - EMBED_LINKS
---
### getUserTrades

**Usage**: .getUserTrades <target>

**Description**: Get trades either you posted or a specific user.

**Category**: Tradeboard

**Module**: Tradeboard

**Requried Channel Permissions to Use**:
 - SEND_MESSAGES
 - EMBED_LINKS
---
### findTrade

**Usage**: .findTrade [pokemon] <form> <shiny> <gender>

**Description**: Searches for a specific trade.

**Category**: Tradeboard

**Module**: Tradeboard

**Requried Channel Permissions to Use**:
 - SEND_MESSAGES
 - EMBED_LINKS
---
### getTrade

**Usage**: .getTrade [tradeId]

**Description**: Gets a specific trade by ID.

**Category**: Tradeboard

**Module**: Tradeboard

**Requried Channel Permissions to Use**:
 - ADD_REACTIONS
 - SEND_MESSAGES
 - MANAGE_MESSAGES
 - EMBED_LINKS
 - USE_EXTERNAL_EMOJIS
---
### lookingFor

**Usage**: .lookingFor [pokemon] <form> <shiny> <gender>

**Description**: Looks for a trade matching your search, creates one if it doesn't exist.

**Category**: Tradeboard

**Module**: Tradeboard

**Requried Channel Permissions to Use**:
 - SEND_MESSAGES
 - EMBED_LINKS
---
### removeTrade

**Usage**: .removeTrade [postId]

**Description**: Removes a given trade posted by yourself from the tradeboard.

**Category**: Tradeboard

**Module**: Tradeboard

**Requried Channel Permissions to Use**:
 - SEND_MESSAGES
---
