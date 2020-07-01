# 1. Introduction
This document details the additional commands provided in this project. Commands are added via custom modules, which must be enabled. Custom modules which replace a native module require the native version to be disabled to function correctly.

Some commands rely on third party services to operate. These are provided on an opt-in basis. Instructions for opting-in and revoking access will be provided.

# 2. Commands
## 2.1. custom/customCommands.js
Replaces the native module `commands/customCommands.js`.  
Enables a websocket connection to the existing `NewPanelSocketServer` to update the alias list.
Adds additional custom command tags.

### 2.1.1. !aliaslist
Requires:
 - Google OAuth 2.0 Client ID `config/spreadsheet-credentials.json`
 - Google Sheets API enabled
 - Google Drive API enabled

Usage:
 - `!aliaslist`

Returns a Google Spreadsheets link to a publicly readable list of aliases PhantomBot has registered.

### 2.2.2 (readfileline) custom command tag
Usage:
 - `(readfileline <filename>)`

Prints the nth line of the specified file, when invoked with an argument. E.g: `!sample 2` would print the 2nd line of the file registered to the `!sample` custom command.

## 2.2. custom/youtubePlayer.js
Replaces the native module `systems/youtubePlayer.js`.  
Enables a websocket connection to the existing `YTWebSocketSecureServer` to update the song list and current song.  

Changes the Youtube embed query parameter `controls=0` to `controls=2` for additional controls.

### 2.2.1. !songlist
Requires:
 - Google OAuth 2.0 Client ID `config/spreadsheet-credentials.json`
 - Google Sheets API enabled
 - Google Drive API enabled

Usage:
 - `!songlist`

Returns a Google Spreadsheets link to a publicly readable songlist.

### 2.2.2. !ytp delrequestat
Usage:
 - `!ytp delrequestat [index]`

Deletes the song request at the provided `index`.

See: [!ytp indexingmode](#223-ytp-indexingmode)

### 2.2.3. !ytp indexingmode
Usage:
 - `!ytp indexingmode [0 or 1]`

Changes the indexing mode for other commands to `0` or `1`.

### 2.2.4. !ytp moverequest
Usage:
 - `!ytp moverequest [source index] [destination index]`

Moves a song request from the `source index` to the `destination index`.

See: [!ytp indexingmode](#223-ytp-indexingmode)

### 2.2.5. !ytp promoterequest
Usage:
 - `!ytp promoterequest [index]`

Moves a song request at the provided `index` to the top of the queue.

See: [!ytp indexingmode](#223-ytp-indexingmode)

### 2.2.6. !ytp setrequestmax (!ytp limit)
Extends the native `!ytp setrequestmax` command.

Usage:
 - `!ytp setrequestmax [limit]`
 - `!ytp setrequestmax ['mod' or 'vip' or 'sub'] [limit]`

Sets the concurrent song requests limit for users without a role, with the Moderator role ('mod'), with the VIP role ('vip'), or with the Subscriber role ('sub'). Users can request a number of songs equal to the maximum among all roles they belong to, including no role.