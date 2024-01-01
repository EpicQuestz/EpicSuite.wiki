# Plugin Configuration
EpicSuite has various configuration options available in the `config.yml`.
Examples of how to configure the plugin are showcased here.

### Resourcepacks

```
resourcepacks:
  legacy:
    url: "https://downloads.epicquestz.com/files/ResourcePacks/EQPack_3.0.zip" # URL of the resource pack to download when using /rp
    hash: "90E81B922E60EEB82844CF1568C468F1847954DB" # Resource pack file hash to verify that the downloaded file is the correct one
  rohan:
    url: "https://downloads.epicquestz.com/files/ResourcePacks/Rohan/EQPack_Rohan-0.3.zip"
    hash: "f2cedb5a55239973b91ba26f4d1cd5025c23abf1"
```

### Pack update
EpicQuestz has an automated pipeline that builds and deploys our resource packs.

```
packupdate:
  enabled: true # Allow console to automatically update resource packs
  baseurl: "https://downloads.epicquestz.com/files/ResourcePacks/autouploaded" # Base URL of the resource pack directory
```

### Tablist

```
tablist:
  header: "\n §2Epic§4Questz\n§7Welcome to the server {player}.\n" # Header of the tablist
  footer: "\n   §7Visit our website at www.epicquestz.com   \n " # Footer of the tablist
```

### Groups
Groups are used to organize players in the tablist according to their server rank. Players also share the same colors as their groups.

```
groups:
  creator:
    priority: 1 # Lower value means higher in tablist
    color: DARK_RED
  admin:
    priority: 2
    color: GOLD
  default:
    priority: 3
    color: GRAY
```

### Auto broadcaster
Automatically broadcast messages every x minutes.

```
autobroadcast:
  delay: 8
  messages:
    - 'This message will be broadcasted every <delay> minutes'
    - 'Consider voting for our server to help us get new players! Use &b/vote'
```

### Voting

```
votelinks:
  - "https://www.planetminecraft.com/server/epicquestz/vote/"
  - "https://minecraft-mp.com/server/270218/vote/"```
```

### Donating

```
donationurl: "https://ko-fi.com/epicquestz"
```

### Applying

```
applyurl: "https://forums.epicquestz.com/t/-/179"
```

### Rank perks
List which perks apply to which donation ranks.

```
perks:
  Iron:
    pricing: "10€"
    perks:
      - "Receive in-game 'emote' commands"
      - "[Donor] tag on discord"
  Gold:
    pricing: "25€"
    perks:
      - "Access to custom join & leave messages"
  Emerald:
    pricing: "40€"
    perks:
      - "Access to the /tptoggle command to prevent other users from teleporting to you"
  Diamond:
    pricing: "55€"
    perks:
      - "Access to the via Discord bridged server chat"
  Obsidian:
    pricing: "70€+"
    perks:
      - "Special mention on Website & Discord"
      - "Ability to change your nickname"
```