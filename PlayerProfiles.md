## About Player Profiles
Player profiles are a feature of Starota that allows players to easily share some information about themselves with the community.  Profiles can show such features as your Pokemon Go username, level, and team, as well as optionally your real name, trainer code, and alternate accounts.

Your profile will be default show your team logo, but if you also have a trainer card setup on [TheSilphRoad.com](http://thesilphroad.com/), it will instead show your avatar from your card and a link to your card.  If you are a patron of Starota, it will also show your patron tier.

![Player Profile Sample](http://assets.myles-selim.us/starota/wiki/player_profile.png)

## Commands

_all sample commands use the default command prefix, `.`_

---
### register

**Usage**: .register [poGoName] [target] [team] [level]

**Description**: Registers the given user and assigns them a profile.

**Category**: Profiles

**Module**: PlayerProfiles

**Required Permission to Use**: ADMINISTRATOR

**Requried Channel Permissions to Use**:
 - SEND_MESSAGES
 - MANAGE_MESSAGES
 - EMBED_LINKS
 - MANAGE_ROLES
---
### updateProfile

**Usage**: .updateProfile [level/trainerCode/realName/alt] [value]

**Admin Usage**: .updateProfile [level/trainerCode/realName/alt/username/team] [value] <target>

**Description**: Update parts of your profile.

**Category**: Profiles

**Module**: PlayerProfiles

**Requried Channel Permissions to Use**:
 - SEND_MESSAGES
---
### profile

**Usage**: .profile <target>

**Description**: Views a user's profile.

**Category**: Profiles

**Module**: PlayerProfiles

**Requried Channel Permissions to Use**:
 - SEND_MESSAGES
 - EMBED_LINKS
---
### sregister

**Usage**: .sregister [poGoName] [level] <team>

**Description**: Registers your own profile and assigns you a profile.

**Category**: Profiles

**Module**: PlayerProfiles

**Requried Channel Permissions to Use**:
 - SEND_MESSAGES
 - MANAGE_MESSAGES
 - EMBED_LINKS
 - MANAGE_ROLES
---
### getProfilelessPlayers

**Usage**: .getProfilelessPlayers

**Description**: ADD A DESCRIPTION

**Category**: Profiles

**Module**: PlayerProfiles

**Required Permission to Use**: ADMINISTRATOR

**Requried Channel Permissions to Use**:
 - SEND_MESSAGES
 - EMBED_LINKS
---
### profileHelp

**Usage**: .profileHelp

**Description**: Displays profile help information.

**Category**: Profiles

**Module**: PlayerProfiles

**Requried Channel Permissions to Use**:
 - SEND_MESSAGES
 - EMBED_LINKS
---
