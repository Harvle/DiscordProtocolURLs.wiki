## Contents
### Enums
> [LibraryActionName](#LibraryActionName)  

### Methods
> _[_buildURL](#_buildURLurl-clickable)_ 🅿  
> [accountLogin](#accountLoginredirectto-discordClickable)  
> [accountRegister](#accountRegisterredirectto-discordClickable)  
> [accountReset](#accountResetdiscordClickable)  
> [accountRestore](#accountRestorediscordClickable)  
> [apps](#appsdiscordClickable)  
> [dmChannel](#dmChannelchannelId-discordClickable)  
> [dmFavorites](#dmFavoritesdiscordClickable)  
> [dmFavoritesChannel](#dmFavoritesChannelchannelId-discordClickable)  
> [dmMessage](#dmMessagechannelId-messageId-discordClickable)  
> [dmRequests](#dmRequestsdiscordClickable)  
> [friends](#friendsdiscordClickable)  
> [gift](#giftgiftCode-discordClickable)  
> [giftWithLogin](#giftWithLogingiftCode-discordClickable)  
> [guild](#guildguildId-discordClickable)  
> [guildChannel](#guildChannelguildId-channelId-discordClickable)  
> [guildDiscovery](#guildDiscoverydiscordClickable)  
> [guildEvent](#guildEventguildId-eventId-discordClickable)  
> [guildHomeChannel](#guildHomeChannelguildId-discordClickable)  
> [guildHubMembershipScreening](#guildHubMembershipScreeningguildId-discordClickable)  
> [guildMembershipScreening](#guildMembershipScreeningguildId-discordClickable)  
> [guildMessage](#guildmessageguildid-channelid-messageid-discordclickable)  
> [guildRoleSubscriptions](#guildrolesubscriptionsguildid-discordclickable)  
> [guildSettingsAnalytics](#guildsettingsanalyticsguildid-discordclickable)  
> [guildSettingsAppDirectory](#guildsettingsappdirectoryguildid-discordclickable)  
> [guildSettingsAuditLog](#guildsettingsauditlogguildid-discordclickable)  
> [guildSettingsBans](#guildsettingsbansguildid-discordclickable)  
> [guildSettingsCommunity](#guildsettingscommunityguildid-discordclickable)  
> [guildSettingsCommunityWelcome](#guildsettingscommunitywelcomeguildid-discordclickable)  
> [guildSettingsDelete](#guildsettingsdeleteguildid-discordclickable)  
> [guildSettingsDiscovery](#guildsettingsdiscoveryguildid-discordclickable)  
> [guildSettingsEmoji](#guildsettingsemojiguildid-discordclickable)  
> [guildSettingsGuildPremium](#guildsettingsguildpremiumguildid-discordclickable)  
> [guildSettingsGuildTemplates](#guildsettingsguildtemplatesguildid-discordclickable)  
> [guildSettingsInstantInvites](#guildsettingsinstantinvitesguildid-discordclickable)  
> [guildSettingsIntegrations](#guildsettingsintegrationsguildid-discordclickable)  
> [guildSettingsMemberVerification](#guildsettingsmemberverificationguildid-discordclickable)  
> [guildSettingsMembers](#guildsettingsmembersguildid-discordclickable)  
> [guildSettingsModeration](#guildsettingsmoderationguildid-discordclickable)  
> [guildSettingsOnboarding](#guildsettingsonboardingguildid-discordclickable)  
> [guildSettingsOverview](#guildsettingsoverviewguildid-discordclickable)  
> [guildSettingsPartner](#guildsettingspartnerguildid-discordclickable)  
> [guildSettingsRoles](#guildsettingsrolesguildid-discordclickable)  
> [guildSettingsRoleSubscriptions](#guildsettingsrolesubscriptionsguildid-discordclickable)  
> [guildSettingsStickers](#guildsettingsstickersguildid-discordclickable)  
> [guildSettingsVanityURL](#guildsettingsvanityurlguildid-discordclickable)  
> [guildSettingsWidget](#guildsettingswidgetguildid-discordclickable)  
> [home](#homediscordclickable)  
> [library](#librarydiscordclickable)  
> [libraryInventory](#libraryinventorydiscordclickable)  
> [libraryItemActions](#libraryitemactionsskuid-actiontype-discordclickable)  
> [librarySettings](#librarysettingsdiscordclickable)  
> [newServer](#newserverdiscordclickable)  
> [serverInvite](#serverinviteinvitecode-discordclickable)  
> [serverInviteWithLogin](#serverinvitewithlogininvitecode-discordclickable)  
> [store](#storediscordclickable)  
> ~~[storePageApplication](#storepageapplicationapplicationid-discordclickable-%EF%B8%8F)~~ ⚠️  
> ~~[storePageSKU](#storepageskuskuid-discordclickable-%EF%B8%8F)~~ ⚠️  
> [userProfile](#userprofileuserid-discordclickable)  
> [userSettingsAccessiblility](#usersettingsaccessibilitydiscordclickable)  
> [userSettingsAccount](#usersettingsaccountdiscordclickable)  
> [userSettingsActivityPrivacy](#usersettingsactivityprivacydiscordclickable)  
> [userSettingsAdvanced](#usersettingsadvanceddiscordclickable)  
> [userSettingsAppearance](#usersettingsappearancediscordclickable)  
> [userSettingsAuthorizedApps](#usersettingsauthorizedappsdiscordclickable)  
> [userSettingsBilling](#usersettingsbillingdiscordclickable)  
> [userSettingsChangelogs](#usersettingschangelogsdiscordclickable)  
> [userSettingsConnections](#usersettingsconnectionsdiscordclickable)  
> [userSettingsDeveloperOptions](#usersettingsdeveloperoptionsdiscordclickable)  
> [userSettingsDismissableContentOptions](#usersettingsdismissablecontentoptionsdiscordclickable)  
> [userSettingsExperiments](#usersettingsexperimentsdiscordclickable)  
> [userSettingsFriendRequests](#usersettingsfriendrequestsdiscordclickable)  
> [userSettingsHotspotOptions](#usersettingshotspotoptionsdiscordclickable)  
> [userSettingsHypesquadOnline](#usersettingshypesquadonlinediscordclickable)  
> [userSettingsInventory](#usersettingsinventorydiscordclickable)  
> [userSettingsKeybinds](#usersettingskeybindsdiscordclickable)  
> [userSettingsLinux](#usersettingslinuxdiscordclickable)  
> [userSettingsLocale](#usersettingslocalediscordclickable)  
> [userSettingsNotifications](#usersettingsnotificationsdiscordclickable)  
> [userSettingsOverlay](#usersettingsoverlaydiscordclickable)  
> [userSettingsPremium](#usersettingspremiumdiscordclickable)  
> [userSettingsPremiumGuildSubscription](#usersettingspremiumguildsubscriptiondiscordclickable)  
> [userSettingsPrivacyAndSafety](#usersettingsprivacyandsafetydiscordclickable)  
> [userSettingsProfileCustomization](#usersettingsprofilecustomizationdiscordclickable)  
> [userSettingsRegisteredGames](#usersettingsregisteredgamesdiscordclickable)  
> [userSettingsStreamerMode](#usersettingsstreamermodediscordclickable)  
> [userSettingsSubscriptions](#usersettingssubscriptionsdiscordclickable)  
> [userSettingsText](#usersettingstextdiscordclickable)  
> [userSettingsVoice](#usersettingsvoicediscordclickable)  
> [userSettingsWindows](#usersettingswindowsdiscordclickable)  

### Properties
> [baseURL](#baseURL-) 🔐

## Enums
### LibraryActionName
> The base URL to use for the protocol  
> | Key | Value |
> | --- | ----- |
> | Launch | `launch` |

## Methods
### ._buildURL(url, clickable) 🅿
> Private - Builds all URLs
> 
> | Parameter | Type | Optional | Default Value | Description |
> | --------- | ---- | -------- | ------------- | ----------- |
> | `url` | [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | ❌ | _none_ | URL to build |
> | `clickable` | [Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) | ❌ | _none_ | If true, will build a link that will be clickable in Discord |
>
> **Returns:** [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)  
> _The given URL as a string, optionally with clickable markdown_

### .accountLogin(redirectTo, discordClickable)
> Goes to the account login page, and optionally will redirect to a specific URL  
> * Link format: `discord://-/login`  
> * Link format with redirection: `discord://-/login?redirect_to=<redirectTo>`  
> 
> | Parameter | Type | Optional | Default Value | Description |
> | --------- | ---- | -------- | ------------- | ----------- |
> | `redirectTo` | [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | ✔️ | _none_ | If supplied, when the user logs in, they will be redirected to the specified URL |
> | `discordClickable` | [Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) | ✔️ | `false` | If true, will build a link that will be clickable in Discord |
>
> **Returns:** [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)  
> _The URL as a string, optionally with clickable markdown_

### .accountRegister(redirectTo, discordClickable)
> Goes to the account registration page, and optionally will redirect to a specific URL  
> * Link format: `discord://-/register`  
> * Link format with redirection: `discord://-/register?redirect_to=<redirectTo>`  
> 
> | Parameter | Type | Optional | Default Value | Description |
> | --------- | ---- | -------- | ------------- | ----------- |
> | `redirectTo` | [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | ✔️ | _none_ | If supplied, when the user registers, they will be redirected to the specified URL |
> | `discordClickable` | [Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) | ✔️ | `false` | If true, will build a link that will be clickable in Discord |
>
> **Returns:** [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)  
> _The URL as a string, optionally with clickable markdown_

### .accountReset(discordClickable)
> Goes to the user's reset account page  
> * Link format: `discord://-/reset`  
> 
> | Parameter | Type | Optional | Default Value | Description |
> | --------- | ---- | -------- | ------------- | ----------- |
> | `discordClickable` | [Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) | ✔️ | `false` | If true, will build a link that will be clickable in Discord |
>
> **Returns:** [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)  
> _The URL as a string, optionally with clickable markdown_

### .accountRestore(discordClickable)
> Goes to the user's restore account page  
> * Link format: `discord://-/restore`  
> 
> | Parameter | Type | Optional | Default Value | Description |
> | --------- | ---- | -------- | ------------- | ----------- |
> | `discordClickable` | [Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) | ✔️ | `false` | If true, will build a link that will be clickable in Discord |
>
> **Returns:** [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)  
> _The URL as a string, optionally with clickable markdown_

### .apps(discordClickable)
> Goes to the apps page  
> * Link format: `discord://-/apps`  
> 
> | Parameter | Type | Optional | Default Value | Description |
> | --------- | ---- | -------- | ------------- | ----------- |
> | `discordClickable` | [Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) | ✔️ | `false` | If true, will build a link that will be clickable in Discord |
>
> **Returns:** [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)  
> _The URL as a string, optionally with clickable markdown_

### .dmChannel(channelId, discordClickable)
> Goes to the specified DM channel  
> * Link format: `discord://-/channels/@me/<channelId>`  
> 
> | Parameter | Type | Optional | Default Value | Description |
> | --------- | ---- | -------- | ------------- | ----------- |
> | `channelId` | [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | ❌ | _none_ | The channel ID to use |
> | `discordClickable` | [Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) | ✔️ | `false` | If true, will build a link that will be clickable in Discord |
>
> **Returns:** [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)  
> _The URL as a string, optionally with clickable markdown_

### .dmFavorites(discordClickable)
> Goes to the user's favorites page  
> * Link format: `discord://-/channels/@favorites`  
> 
> | Parameter | Type | Optional | Default Value | Description |
> | --------- | ---- | -------- | ------------- | ----------- |
> | `discordClickable` | [Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) | ✔️ | `false` | If true, will build a link that will be clickable in Discord |
>
> **Returns:** [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)  
> _The URL as a string, optionally with clickable markdown_

### .dmFavoritesChannel(channelId, discordClickable)
> Goes to the specified channel in the user's favorites page  
> * Link format: `discord://-/channels/@favorites/<channelId>`  
> 
> | Parameter | Type | Optional | Default Value | Description |
> | --------- | ---- | -------- | ------------- | ----------- |
> | `channelId` | [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | ❌ | _none_ | The channel ID to use |
> | `discordClickable` | [Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) | ✔️ | `false` | If true, will build a link that will be clickable in Discord |
>
> **Returns:** [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)  
> _The URL as a string, optionally with clickable markdown_

### .dmMessage(channelId, messageId, discordClickable)
> Goes to the specified message, in the specified DM channel  
> * Link format: `discord://-/channels/@me/<channelId>/<messageId>`  
> 
> | Parameter | Type | Optional | Default Value | Description |
> | --------- | ---- | -------- | ------------- | ----------- |
> | `channelId` | [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | ❌ | _none_ | The channel ID to use |
> | `messageId` | [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | ❌ | _none_ | The message ID to use |
> | `discordClickable` | [Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) | ✔️ | `false` | If true, will build a link that will be clickable in Discord |
>
> **Returns:** [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)  
> _The URL as a string, optionally with clickable markdown_

### .dmRequests(discordClickable)
> Goes to the user's message requests page  
> * Link format: `discord://-/message-requests`  
> 
> | Parameter | Type | Optional | Default Value | Description |
> | --------- | ---- | -------- | ------------- | ----------- |
> | `discordClickable` | [Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) | ✔️ | `false` | If true, will build a link that will be clickable in Discord |
>
> **Returns:** [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)  
> _The URL as a string, optionally with clickable markdown_

### .friends(discordClickable)
> Goes to the friends page  
> * Link format: `discord://-/channels/@me`  
> 
> | Parameter | Type | Optional | Default Value | Description |
> | --------- | ---- | -------- | ------------- | ----------- |
> | `discordClickable` | [Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) | ✔️ | `false` | If true, will build a link that will be clickable in Discord |
>
> **Returns:** [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)  
> _The URL as a string, optionally with clickable markdown_

### .gift(giftCode, discordClickable)
> Goes to the gift redemption page  
> * Link format: `discord://-/gifts/<giftCode>`  
> 
> | Parameter | Type | Optional | Default Value | Description |
> | --------- | ---- | -------- | ------------- | ----------- |
> | `giftCode` | [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | ❌ | _none_ | The gift code to use |
> | `discordClickable` | [Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) | ✔️ | `false` | If true, will build a link that will be clickable in Discord |
>
> **Returns:** [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)  
> _The URL as a string, optionally with clickable markdown_

### .giftWithLogin(giftCode, discordClickable)
> Goes to the gift redemption page, with a login prompt  
> * Link format: `discord://-/gifts/<giftCode>/login`  
> 
> | Parameter | Type | Optional | Default Value | Description |
> | --------- | ---- | -------- | ------------- | ----------- |
> | `giftCode` | [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | ❌ | _none_ | The gift code to use |
> | `discordClickable` | [Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) | ✔️ | `false` | If true, will build a link that will be clickable in Discord |
>
> **Returns:** [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)  
> _The URL as a string, optionally with clickable markdown_

### .guild(guildId, discordClickable)
> Goes to the specified guild  
> * Link format: `discord://-/channels/<guildId>`  
> 
> | Parameter | Type | Optional | Default Value | Description |
> | --------- | ---- | -------- | ------------- | ----------- |
> | `guildId` | [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | ❌ | _none_ | The guild ID to use |
> | `discordClickable` | [Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) | ✔️ | `false` | If true, will build a link that will be clickable in Discord |
>
> **Returns:** [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)  
> _The URL as a string, optionally with clickable markdown_

### .guildChannel(guildId, channelId, discordClickable)
> Goes to the specified channel, in the specified guild  
> * Link format: `discord://-/channels/<guildId>/<channelId>`  
> 
> | Parameter | Type | Optional | Default Value | Description |
> | --------- | ---- | -------- | ------------- | ----------- |
> | `guildId` | [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | ❌ | _none_ | The guild ID to use |
> | `channelId` | [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | ❌ | _none_ | The channel ID to use |
> | `discordClickable` | [Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) | ✔️ | `false` | If true, will build a link that will be clickable in Discord |
>
> **Returns:** [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)  
> _The URL as a string, optionally with clickable markdown_

### .guildDiscovery(discordClickable)
> Goes to the guild discovery page  
> * Link format: `discord://-/guild-discovery`  
> 
> | Parameter | Type | Optional | Default Value | Description |
> | --------- | ---- | -------- | ------------- | ----------- |
> | `discordClickable` | [Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) | ✔️ | `false` | If true, will build a link that will be clickable in Discord |
>
> **Returns:** [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)  
> _The URL as a string, optionally with clickable markdown_

### .guildEvent(guildId, eventId, discordClickable)
> Goes to the specified event, in the specified guild  
> * Link format: `discord://-/channels/<guildId>/<eventId>`  
> 
> | Parameter | Type | Optional | Default Value | Description |
> | --------- | ---- | -------- | ------------- | ----------- |
> | `guildId` | [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | ❌ | _none_ | The guild ID to use |
> | `eventId` | [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | ❌ | _none_ | The event ID to use |
> | `discordClickable` | [Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) | ✔️ | `false` | If true, will build a link that will be clickable in Discord |
>
> **Returns:** [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)  
> _The URL as a string, optionally with clickable markdown_

### .guildHomeChannel(guildId, discordClickable)
> Goes to the specified guild's home channel  
> * Link format: `discord://-/channels/<guildId>/@home`  
> 
> | Parameter | Type | Optional | Default Value | Description |
> | --------- | ---- | -------- | ------------- | ----------- |
> | `guildId` | [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | ❌ | _none_ | The guild ID to use |
> | `discordClickable` | [Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) | ✔️ | `false` | If true, will build a link that will be clickable in Discord |
>
> **Returns:** [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)  
> _The URL as a string, optionally with clickable markdown_

### .guildHubMembershipScreening(guildId, discordClickable)
> Goes to the specified guild hub's membership screening page  
> * Link format: `discord://-/member-verification-for-hub/<guildId>`  
> 
> | Parameter | Type | Optional | Default Value | Description |
> | --------- | ---- | -------- | ------------- | ----------- |
> | `guildId` | [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | ❌ | _none_ | The guild ID to use |
> | `discordClickable` | [Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) | ✔️ | `false` | If true, will build a link that will be clickable in Discord |
>
> **Returns:** [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)  
> _The URL as a string, optionally with clickable markdown_

### .guildMembershipScreening(guildId, discordClickable)
> Goes to the specified guild's membership screening page  
> * Link format: `discord://-/member-verification/<guildId>`  
> 
> | Parameter | Type | Optional | Default Value | Description |
> | --------- | ---- | -------- | ------------- | ----------- |
> | `guildId` | [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | ❌ | _none_ | The guild ID to use |
> | `discordClickable` | [Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) | ✔️ | `false` | If true, will build a link that will be clickable in Discord |
>
> **Returns:** [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)  
> _The URL as a string, optionally with clickable markdown_

### .guildMessage(guildId, channelId, messageId, discordClickable)
> Goes to the specified message, in the specified channel, in the specified guild  
> * Link format: `discord://-/channels/<guildId>/<channelId>/<messageId>`  
> 
> | Parameter | Type | Optional | Default Value | Description |
> | --------- | ---- | -------- | ------------- | ----------- |
> | `guildId` | [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | ❌ | _none_ | The guild ID to use |
> | `channelId` | [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | ❌ | _none_ | The channel ID to use |
> | `messageId` | [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | ❌ | _none_ | The message ID to use |
> | `discordClickable` | [Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) | ✔️ | `false` | If true, will build a link that will be clickable in Discord |
>
> **Returns:** [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)  
> _The URL as a string, optionally with clickable markdown_

### .guildRoleSubscriptions(guildId, discordClickable)
> Goes to the specified guild's role subscriptions page  
> * Link format: `discord://-/guild-role-subscriptions/<guildId>`  
> 
> | Parameter | Type | Optional | Default Value | Description |
> | --------- | ---- | -------- | ------------- | ----------- |
> | `guildId` | [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | ❌ | _none_ | The guild ID to use |
> | `discordClickable` | [Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) | ✔️ | `false` | If true, will build a link that will be clickable in Discord |
>
> **Returns:** [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)  
> _The URL as a string, optionally with clickable markdown_

### .guildSettingsAnalytics(guildId, discordClickable)
> Goes to the specified guild's analytics settings page  
> * Link format: `discord://-/guilds/<guildId>/settings/analytics`  
> 
> | Parameter | Type | Optional | Default Value | Description |
> | --------- | ---- | -------- | ------------- | ----------- |
> | `guildId` | [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | ❌ | _none_ | The guild ID to use |
> | `discordClickable` | [Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) | ✔️ | `false` | If true, will build a link that will be clickable in Discord |
>
> **Returns:** [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)  
> _The URL as a string, optionally with clickable markdown_

### .guildSettingsAppDirectory(guildId, discordClickable)
> Goes to the specified guild's app directory settings page  
> * Link format: `discord://-/guilds/<guildId>/settings/app-directory`  
> 
> | Parameter | Type | Optional | Default Value | Description |
> | --------- | ---- | -------- | ------------- | ----------- |
> | `guildId` | [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | ❌ | _none_ | The guild ID to use |
> | `discordClickable` | [Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) | ✔️ | `false` | If true, will build a link that will be clickable in Discord |
>
> **Returns:** [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)  
> _The URL as a string, optionally with clickable markdown_

### .guildSettingsAuditLog(guildId, discordClickable)
> Goes to the specified guild's audit log settings page  
> * Link format: `discord://-/guilds/<guildId>/settings/audit-log`  
> 
> | Parameter | Type | Optional | Default Value | Description |
> | --------- | ---- | -------- | ------------- | ----------- |
> | `guildId` | [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | ❌ | _none_ | The guild ID to use |
> | `discordClickable` | [Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) | ✔️ | `false` | If true, will build a link that will be clickable in Discord |
>
> **Returns:** [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)  
> _The URL as a string, optionally with clickable markdown_

### .guildSettingsBans(guildId, discordClickable)
> Goes to the specified guild's bans settings page  
> * Link format: `discord://-/guilds/<guildId>/settings/bans`  
> 
> | Parameter | Type | Optional | Default Value | Description |
> | --------- | ---- | -------- | ------------- | ----------- |
> | `guildId` | [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | ❌ | _none_ | The guild ID to use |
> | `discordClickable` | [Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) | ✔️ | `false` | If true, will build a link that will be clickable in Discord |
>
> **Returns:** [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)  
> _The URL as a string, optionally with clickable markdown_

### .guildSettingsCommunity(guildId, discordClickable)
> Goes to the specified guild's community settings page  
> * Link format: `discord://-/guilds/<guildId>/settings/community`  
> 
> | Parameter | Type | Optional | Default Value | Description |
> | --------- | ---- | -------- | ------------- | ----------- |
> | `guildId` | [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | ❌ | _none_ | The guild ID to use |
> | `discordClickable` | [Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) | ✔️ | `false` | If true, will build a link that will be clickable in Discord |
>
> **Returns:** [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)  
> _The URL as a string, optionally with clickable markdown_

### .guildSettingsCommunityWelcome(guildId, discordClickable)
> Goes to the specified guild's community welcome settings page  
> * Link format: `discord://-/guilds/<guildId>/settings/community-welcome`  
> 
> | Parameter | Type | Optional | Default Value | Description |
> | --------- | ---- | -------- | ------------- | ----------- |
> | `guildId` | [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | ❌ | _none_ | The guild ID to use |
> | `discordClickable` | [Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) | ✔️ | `false` | If true, will build a link that will be clickable in Discord |
>
> **Returns:** [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)  
> _The URL as a string, optionally with clickable markdown_

### .guildSettingsDelete(guildId, discordClickable)
> Goes to the specified guild's delete settings page  
> * Link format: `discord://-/guilds/<guildId>/settings/delete`  
> 
> | Parameter | Type | Optional | Default Value | Description |
> | --------- | ---- | -------- | ------------- | ----------- |
> | `guildId` | [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | ❌ | _none_ | The guild ID to use |
> | `discordClickable` | [Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) | ✔️ | `false` | If true, will build a link that will be clickable in Discord |
>
> **Returns:** [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)  
> _The URL as a string, optionally with clickable markdown_

### .guildSettingsDiscovery(guildId, discordClickable)
> Goes to the specified guild's discovery settings page  
> * Link format: `discord://-/guilds/<guildId>/settingsdiscovery/`  
> 
> | Parameter | Type | Optional | Default Value | Description |
> | --------- | ---- | -------- | ------------- | ----------- |
> | `guildId` | [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | ❌ | _none_ | The guild ID to use |
> | `discordClickable` | [Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) | ✔️ | `false` | If true, will build a link that will be clickable in Discord |
>
> **Returns:** [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)  
> _The URL as a string, optionally with clickable markdown_

### .guildSettingsEmoji(guildId, discordClickable)
> Goes to the specified guild's emoji settings page  
> * Link format: `discord://-/guilds/<guildId>/settings/emoji`  
> 
> | Parameter | Type | Optional | Default Value | Description |
> | --------- | ---- | -------- | ------------- | ----------- |
> | `guildId` | [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | ❌ | _none_ | The guild ID to use |
> | `discordClickable` | [Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) | ✔️ | `false` | If true, will build a link that will be clickable in Discord |
>
> **Returns:** [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)  
> _The URL as a string, optionally with clickable markdown_

### .guildSettingsGuildPremium(guildId, discordClickable)
> Goes to the specified guild's premium (nitro server boosts) settings page  
> * Link format: `discord://-/guilds/<guildId>/settings/guild-premium`  
> 
> | Parameter | Type | Optional | Default Value | Description |
> | --------- | ---- | -------- | ------------- | ----------- |
> | `guildId` | [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | ❌ | _none_ | The guild ID to use |
> | `discordClickable` | [Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) | ✔️ | `false` | If true, will build a link that will be clickable in Discord |
>
> **Returns:** [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)  
> _The URL as a string, optionally with clickable markdown_

### .guildSettingsGuildTemplates(guildId, discordClickable)
> Goes to the specified guild's guild templates settings page  
> * Link format: `discord://-/guilds/<guildId>/settings/guild-templates`  
> 
> | Parameter | Type | Optional | Default Value | Description |
> | --------- | ---- | -------- | ------------- | ----------- |
> | `guildId` | [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | ❌ | _none_ | The guild ID to use |
> | `discordClickable` | [Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) | ✔️ | `false` | If true, will build a link that will be clickable in Discord |
>
> **Returns:** [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)  
> _The URL as a string, optionally with clickable markdown_

### .guildSettingsInstantInvites(guildId, discordClickable)
> Goes to the specified guild's instant invites settings page  
> * Link format: `discord://-/guilds/<guildId>/settings/instant-invites`  
> 
> | Parameter | Type | Optional | Default Value | Description |
> | --------- | ---- | -------- | ------------- | ----------- |
> | `guildId` | [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | ❌ | _none_ | The guild ID to use |
> | `discordClickable` | [Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) | ✔️ | `false` | If true, will build a link that will be clickable in Discord |
>
> **Returns:** [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)  
> _The URL as a string, optionally with clickable markdown_

### .guildSettingsIntegrations(guildId, discordClickable)
> Goes to the specified guild's integrations settings page  
> * Link format: `discord://-/guilds/<guildId>/settings/integrations`  
> 
> | Parameter | Type | Optional | Default Value | Description |
> | --------- | ---- | -------- | ------------- | ----------- |
> | `guildId` | [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | ❌ | _none_ | The guild ID to use |
> | `discordClickable` | [Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) | ✔️ | `false` | If true, will build a link that will be clickable in Discord |
>
> **Returns:** [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)  
> _The URL as a string, optionally with clickable markdown_

### .guildSettingsMemberVerification(guildId, discordClickable)
> Goes to the specified guild's member verification settings page  
> * Link format: `discord://-/guilds/<guildId>/settings/member-verification`  
> 
> | Parameter | Type | Optional | Default Value | Description |
> | --------- | ---- | -------- | ------------- | ----------- |
> | `guildId` | [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | ❌ | _none_ | The guild ID to use |
> | `discordClickable` | [Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) | ✔️ | `false` | If true, will build a link that will be clickable in Discord |
>
> **Returns:** [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)  
> _The URL as a string, optionally with clickable markdown_

### .guildSettingsMembers(guildId, discordClickable)
> Goes to the specified guild's members settings page  
> * Link format: `discord://-/guilds/<guildId>/settings/members`  
> 
> | Parameter | Type | Optional | Default Value | Description |
> | --------- | ---- | -------- | ------------- | ----------- |
> | `guildId` | [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | ❌ | _none_ | The guild ID to use |
> | `discordClickable` | [Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) | ✔️ | `false` | If true, will build a link that will be clickable in Discord |
>
> **Returns:** [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)  
> _The URL as a string, optionally with clickable markdown_

### .guildSettingsModeration(guildId, discordClickable)
> Goes to the specified guild's moderation settings page  
> * Link format: `discord://-/guilds/<guildId>/settings/moderation`  
> 
> | Parameter | Type | Optional | Default Value | Description |
> | --------- | ---- | -------- | ------------- | ----------- |
> | `guildId` | [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | ❌ | _none_ | The guild ID to use |
> | `discordClickable` | [Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) | ✔️ | `false` | If true, will build a link that will be clickable in Discord |
>
> **Returns:** [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)  
> _The URL as a string, optionally with clickable markdown_

### .guildSettingsOnboarding(guildId, discordClickable)
> Goes to the specified guild's onboarding settings page  
> * Link format: `discord://-/guilds/<guildId>/settings/onboarding`  
> 
> | Parameter | Type | Optional | Default Value | Description |
> | --------- | ---- | -------- | ------------- | ----------- |
> | `guildId` | [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | ❌ | _none_ | The guild ID to use |
> | `discordClickable` | [Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) | ✔️ | `false` | If true, will build a link that will be clickable in Discord |
>
> **Returns:** [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)  
> _The URL as a string, optionally with clickable markdown_

### .guildSettingsOverview(guildId, discordClickable)
> Goes to the specified guild's overview settings page  
> * Link format: `discord://-/guilds/<guildId>/settings/overview`  
> 
> | Parameter | Type | Optional | Default Value | Description |
> | --------- | ---- | -------- | ------------- | ----------- |
> | `guildId` | [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | ❌ | _none_ | The guild ID to use |
> | `discordClickable` | [Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) | ✔️ | `false` | If true, will build a link that will be clickable in Discord |
>
> **Returns:** [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)  
> _The URL as a string, optionally with clickable markdown_

### .guildSettingsPartner(guildId, discordClickable)
> Goes to the specified guild's partner settings page  
> * Link format: `discord://-/guilds/<guildId>/settings/partner`  
> 
> | Parameter | Type | Optional | Default Value | Description |
> | --------- | ---- | -------- | ------------- | ----------- |
> | `guildId` | [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | ❌ | _none_ | The guild ID to use |
> | `discordClickable` | [Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) | ✔️ | `false` | If true, will build a link that will be clickable in Discord |
>
> **Returns:** [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)  
> _The URL as a string, optionally with clickable markdown_

### .guildSettingsRoles(guildId, discordClickable)
> Goes to the specified guild's roles settings page  
> * Link format: `discord://-/guilds/<guildId>/settings/roles`  
> 
> | Parameter | Type | Optional | Default Value | Description |
> | --------- | ---- | -------- | ------------- | ----------- |
> | `guildId` | [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | ❌ | _none_ | The guild ID to use |
> | `discordClickable` | [Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) | ✔️ | `false` | If true, will build a link that will be clickable in Discord |
>
> **Returns:** [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)  
> _The URL as a string, optionally with clickable markdown_

### .guildSettingsRoleSubscriptions(guildId, discordClickable)
> Goes to the specified guild's role subscriptions settings page  
> * Link format: `discord://-/guilds/<guildId>/settings/role-subscriptions`  
> 
> | Parameter | Type | Optional | Default Value | Description |
> | --------- | ---- | -------- | ------------- | ----------- |
> | `guildId` | [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | ❌ | _none_ | The guild ID to use |
> | `discordClickable` | [Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) | ✔️ | `false` | If true, will build a link that will be clickable in Discord |
>
> **Returns:** [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)  
> _The URL as a string, optionally with clickable markdown_

### .guildSettingsStickers(guildId, discordClickable)
> Goes to the specified guild's stickers settings page  
> * Link format: `discord://-/guilds/<guildId>/settings/stickers`  
> 
> | Parameter | Type | Optional | Default Value | Description |
> | --------- | ---- | -------- | ------------- | ----------- |
> | `guildId` | [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | ❌ | _none_ | The guild ID to use |
> | `discordClickable` | [Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) | ✔️ | `false` | If true, will build a link that will be clickable in Discord |
>
> **Returns:** [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)  
> _The URL as a string, optionally with clickable markdown_

### .guildSettingsVanityURL(guildId, discordClickable)
> Goes to the specified guild's vanity URL settings page  
> * Link format: `discord://-/guilds/<guildId>/settings/vanity-url`  
> 
> | Parameter | Type | Optional | Default Value | Description |
> | --------- | ---- | -------- | ------------- | ----------- |
> | `guildId` | [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | ❌ | _none_ | The guild ID to use |
> | `discordClickable` | [Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) | ✔️ | `false` | If true, will build a link that will be clickable in Discord |
>
> **Returns:** [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)  
> _The URL as a string, optionally with clickable markdown_

### .guildSettingsWidget(guildId, discordClickable)
> Goes to the specified guild's widget settings page  
> * Link format: `discord://-/guilds/<guildId>/settings/widget`  
> 
> | Parameter | Type | Optional | Default Value | Description |
> | --------- | ---- | -------- | ------------- | ----------- |
> | `guildId` | [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | ❌ | _none_ | The guild ID to use |
> | `discordClickable` | [Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) | ✔️ | `false` | If true, will build a link that will be clickable in Discord |
>
> **Returns:** [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)  
> _The URL as a string, optionally with clickable markdown_

### .home(discordClickable)
> Goes to the home page  
> * Link format: `discord://-/`  
> 
> | Parameter | Type | Optional | Default Value | Description |
> | --------- | ---- | -------- | ------------- | ----------- |
> | `discordClickable` | [Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) | ✔️ | `false` | If true, will build a link that will be clickable in Discord |
>
> **Returns:** [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)  
> _The URL as a string, optionally with clickable markdown_

### .library(discordClickable)
> Goes to the user's library  
> * Link format: `discord://-/library`  
> 
> | Parameter | Type | Optional | Default Value | Description |
> | --------- | ---- | -------- | ------------- | ----------- |
> | `discordClickable` | [Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) | ✔️ | `false` | If true, will build a link that will be clickable in Discord |
>
> **Returns:** [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)  
> _The URL as a string, optionally with clickable markdown_

### .libraryInventory(discordClickable)
> Goes to the user's library inventory  
> * Link format: `discord://-/library/inventory`  
> 
> | Parameter | Type | Optional | Default Value | Description |
> | --------- | ---- | -------- | ------------- | ----------- |
> | `discordClickable` | [Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) | ✔️ | `false` | If true, will build a link that will be clickable in Discord |
>
> **Returns:** [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)  
> _The URL as a string, optionally with clickable markdown_

### .libraryItemActions(skuId, actionType, discordClickable)
> Goes to the user's library inventory  
> * Link format: `discord://-/library/inventory`  
> 
> | Parameter | Type | Optional | Default Value | Description |
> | --------- | ---- | -------- | ------------- | ----------- |
> | `skuId` | [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | ❌ | _none_ | The SKU id to use |
> | `actionType` | [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)<keyof [LibraryActionName](#LibraryActionName)> | ✔️ | _none_ | If provided, will perform the specified action on the specified SKU |
> | `discordClickable` | [Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) | ✔️ | `false` | If true, will build a link that will be clickable in Discord |
>
> **Returns:** [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)  
> _The URL as a string, optionally with clickable markdown_

### .librarySettings(discordClickable)
> Goes to the user's library settings  
> * Link format: `discord://-/library/settings`  
> 
> | Parameter | Type | Optional | Default Value | Description |
> | --------- | ---- | -------- | ------------- | ----------- |
> | `discordClickable` | [Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) | ✔️ | `false` | If true, will build a link that will be clickable in Discord |
>
> **Returns:** [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)  
> _The URL as a string, optionally with clickable markdown_

### .newServer(discordClickable)
> Goes to new server creation page  
> * Link format: `discord://-/guilds/create`  
> 
> | Parameter | Type | Optional | Default Value | Description |
> | --------- | ---- | -------- | ------------- | ----------- |
> | `discordClickable` | [Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) | ✔️ | `false` | If true, will build a link that will be clickable in Discord |
>
> **Returns:** [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)  
> _The URL as a string, optionally with clickable markdown_

### .serverInvite(inviteCode, discordClickable)
> Goes to new server creation page  
> * Link format: `discord://-/invite/<inviteCode>`  
> 
> | Parameter | Type | Optional | Default Value | Description |
> | --------- | ---- | -------- | ------------- | ----------- |
> | `inviteCode` | [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | ❌ | _none_ | The invite code to use |
> | `discordClickable` | [Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) | ✔️ | `false` | If true, will build a link that will be clickable in Discord |
>
> **Returns:** [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)  
> _The URL as a string, optionally with clickable markdown_

### .serverInviteWithLogin(inviteCode, discordClickable)
> Goes to new server creation page  
> * Link format: `discord://-/invite/<inviteCode>/login`  
> 
> | Parameter | Type | Optional | Default Value | Description |
> | --------- | ---- | -------- | ------------- | ----------- |
> | `inviteCode` | [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | ❌ | _none_ | The invite code to use |
> | `discordClickable` | [Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) | ✔️ | `false` | If true, will build a link that will be clickable in Discord |
>
> **Returns:** [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)  
> _The URL as a string, optionally with clickable markdown_

### .store(discordClickable)
> Goes to the store page  
> * Link format: `discord://-/store`  
> 
> | Parameter | Type | Optional | Default Value | Description |
> | --------- | ---- | -------- | ------------- | ----------- |
> | `discordClickable` | [Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) | ✔️ | `false` | If true, will build a link that will be clickable in Discord |
>
> **Returns:** [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)  
> _The URL as a string, optionally with clickable markdown_

### ~~.storePageApplication(applicationId, discordClickable)~~ ⚠️
> **DEPRECATED:** Discord has removed support for the store, thus this URL no longer works!  
>
> Goes to the specified application's store page  
> * Link format: `discord://-/store/applications/<applicationId>`  
> 
> | Parameter | Type | Optional | Default Value | Description |
> | --------- | ---- | -------- | ------------- | ----------- |
> | `applicationId` | [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | ❌ | _none_ | The application id to use |
> | `discordClickable` | [Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) | ✔️ | `false` | If true, will build a link that will be clickable in Discord |
>
> **Returns:** [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)  
> _The URL as a string, optionally with clickable markdown_

### ~~.storePageSKU(skuId, discordClickable)~~ ⚠️
> **DEPRECATED:** Discord has removed support for the store, thus this URL no longer works!  
>
> Goes to the specified SKU's store page  
> * Link format: `discord://-/store/skus/<skuId>`  
> 
> | Parameter | Type | Optional | Default Value | Description |
> | --------- | ---- | -------- | ------------- | ----------- |
> | `skuId` | [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | ❌ | _none_ | The SKU id to use |
> | `discordClickable` | [Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) | ✔️ | `false` | If true, will build a link that will be clickable in Discord |
>
> **Returns:** [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)  
> _The URL as a string, optionally with clickable markdown_

### .userProfile(userId, discordClickable)
> Goes to the specified user's profile popout  
> * Link format: `discord://-/users/<userId>`  
> 
> | Parameter | Type | Optional | Default Value | Description |
> | --------- | ---- | -------- | ------------- | ----------- |
> | `userId` | [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | ❌ | _none_ | The user id to use |
> | `discordClickable` | [Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) | ✔️ | `false` | If true, will build a link that will be clickable in Discord |
>
> **Returns:** [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)  
> _The URL as a string, optionally with clickable markdown_

### .userSettingsAccessibility(discordClickable)
> Goes to the user's accessibility settings page  
> * Link format: `discord://-/settings/accessibility`  
> 
> | Parameter | Type | Optional | Default Value | Description |
> | --------- | ---- | -------- | ------------- | ----------- |
> | `discordClickable` | [Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) | ✔️ | `false` | If true, will build a link that will be clickable in Discord |
>
> **Returns:** [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)  
> _The URL as a string, optionally with clickable markdown_

### .userSettingsAccount(discordClickable)
> Goes to the user's account settings page  
> * Link format: `discord://-/settings/account`  
> 
> | Parameter | Type | Optional | Default Value | Description |
> | --------- | ---- | -------- | ------------- | ----------- |
> | `discordClickable` | [Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) | ✔️ | `false` | If true, will build a link that will be clickable in Discord |
>
> **Returns:** [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)  
> _The URL as a string, optionally with clickable markdown_

### .userSettingsActivityPrivacy(discordClickable)
> Goes to the user's activity privacy settings page  
> * Link format: `discord://-/settings/activity-privacy`  
> 
> | Parameter | Type | Optional | Default Value | Description |
> | --------- | ---- | -------- | ------------- | ----------- |
> | `discordClickable` | [Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) | ✔️ | `false` | If true, will build a link that will be clickable in Discord |
>
> **Returns:** [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)  
> _The URL as a string, optionally with clickable markdown_

### .userSettingsAdvanced(discordClickable)
> Goes to the user's advanced settings page  
> * Link format: `discord://-/settings/advanced`  
> 
> | Parameter | Type | Optional | Default Value | Description |
> | --------- | ---- | -------- | ------------- | ----------- |
> | `discordClickable` | [Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) | ✔️ | `false` | If true, will build a link that will be clickable in Discord |
>
> **Returns:** [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)  
> _The URL as a string, optionally with clickable markdown_

### .userSettingsAppearance(discordClickable)
> Goes to the user's appearance settings page  
> * Link format: `discord://-/settings/appearance`  
> 
> | Parameter | Type | Optional | Default Value | Description |
> | --------- | ---- | -------- | ------------- | ----------- |
> | `discordClickable` | [Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) | ✔️ | `false` | If true, will build a link that will be clickable in Discord |
>
> **Returns:** [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)  
> _The URL as a string, optionally with clickable markdown_

### .userSettingsAuthorizedApps(discordClickable)
> Goes to the user's authorized apps settings page  
> * Link format: `discord://-/settings/authorized-apps`  
> 
> | Parameter | Type | Optional | Default Value | Description |
> | --------- | ---- | -------- | ------------- | ----------- |
> | `discordClickable` | [Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) | ✔️ | `false` | If true, will build a link that will be clickable in Discord |
>
> **Returns:** [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)  
> _The URL as a string, optionally with clickable markdown_

### .userSettingsBilling(discordClickable)
> Goes to the user's billing settings page  
> * Link format: `discord://-/settings/billing`  
> 
> | Parameter | Type | Optional | Default Value | Description |
> | --------- | ---- | -------- | ------------- | ----------- |
> | `discordClickable` | [Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) | ✔️ | `false` | If true, will build a link that will be clickable in Discord |
>
> **Returns:** [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)  
> _The URL as a string, optionally with clickable markdown_

### .userSettingsChangelogs(discordClickable)
> Goes to the user's changelogs settings page  
> * Link format: `discord://-/settings/changelogs`  
> 
> | Parameter | Type | Optional | Default Value | Description |
> | --------- | ---- | -------- | ------------- | ----------- |
> | `discordClickable` | [Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) | ✔️ | `false` | If true, will build a link that will be clickable in Discord |
>
> **Returns:** [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)  
> _The URL as a string, optionally with clickable markdown_

### .userSettingsConnections(discordClickable)
> Goes to the user's connections settings page  
> * Link format: `discord://-/settings/connections`  
> 
> | Parameter | Type | Optional | Default Value | Description |
> | --------- | ---- | -------- | ------------- | ----------- |
> | `discordClickable` | [Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) | ✔️ | `false` | If true, will build a link that will be clickable in Discord |
>
> **Returns:** [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)  
> _The URL as a string, optionally with clickable markdown_

### .userSettingsDeveloperOptions(discordClickable)
> Goes to the user's developer options settings page  
> * Link format: `discord://-/settings/developer-options`  
> 
> | Parameter | Type | Optional | Default Value | Description |
> | --------- | ---- | -------- | ------------- | ----------- |
> | `discordClickable` | [Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) | ✔️ | `false` | If true, will build a link that will be clickable in Discord |
>
> **Returns:** [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)  
> _The URL as a string, optionally with clickable markdown_

### .userSettingsDismissableContentOptions(discordClickable)
> Goes to the user's dismissable content options settings page  
> * Link format: `discord://-/settings/dismissable-content-options`  
> 
> | Parameter | Type | Optional | Default Value | Description |
> | --------- | ---- | -------- | ------------- | ----------- |
> | `discordClickable` | [Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) | ✔️ | `false` | If true, will build a link that will be clickable in Discord |
>
> **Returns:** [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)  
> _The URL as a string, optionally with clickable markdown_

### .userSettingsExperiments(discordClickable)
> Goes to the user's experiments settings page  
> * Link format: `discord://-/settings/experiments`  
> 
> | Parameter | Type | Optional | Default Value | Description |
> | --------- | ---- | -------- | ------------- | ----------- |
> | `discordClickable` | [Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) | ✔️ | `false` | If true, will build a link that will be clickable in Discord |
>
> **Returns:** [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)  
> _The URL as a string, optionally with clickable markdown_

### .userSettingsFriendRequests(discordClickable)
> Goes to the user's friend requests settings page  
> * Link format: `discord://-/settings/friend-requests`  
> 
> | Parameter | Type | Optional | Default Value | Description |
> | --------- | ---- | -------- | ------------- | ----------- |
> | `discordClickable` | [Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) | ✔️ | `false` | If true, will build a link that will be clickable in Discord |
>
> **Returns:** [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)  
> _The URL as a string, optionally with clickable markdown_

### .userSettingsHotspotOptions(discordClickable)
> Goes to the user's hotspot options settings page  
> * Link format: `discord://-/settings/hotspot-options`  
> 
> | Parameter | Type | Optional | Default Value | Description |
> | --------- | ---- | -------- | ------------- | ----------- |
> | `discordClickable` | [Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) | ✔️ | `false` | If true, will build a link that will be clickable in Discord |
>
> **Returns:** [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)  
> _The URL as a string, optionally with clickable markdown_

### .userSettingsHypesquadOnline(discordClickable)
> Goes to the user's hypesquad online settings page  
> * Link format: `discord://-/settings/hypesquad-online`  
> 
> | Parameter | Type | Optional | Default Value | Description |
> | --------- | ---- | -------- | ------------- | ----------- |
> | `discordClickable` | [Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) | ✔️ | `false` | If true, will build a link that will be clickable in Discord |
>
> **Returns:** [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)  
> _The URL as a string, optionally with clickable markdown_

### .userSettingsInventory(discordClickable)
> Goes to the user's inventory (gift inventory) settings page  
> * Link format: `discord://-/settings/inventory`  
> 
> | Parameter | Type | Optional | Default Value | Description |
> | --------- | ---- | -------- | ------------- | ----------- |
> | `discordClickable` | [Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) | ✔️ | `false` | If true, will build a link that will be clickable in Discord |
>
> **Returns:** [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)  
> _The URL as a string, optionally with clickable markdown_

### .userSettingsKeybinds(discordClickable)
> Goes to the user's keybinds settings page  
> * Link format: `discord://-/settings/keybinds`  
> 
> | Parameter | Type | Optional | Default Value | Description |
> | --------- | ---- | -------- | ------------- | ----------- |
> | `discordClickable` | [Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) | ✔️ | `false` | If true, will build a link that will be clickable in Discord |
>
> **Returns:** [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)  
> _The URL as a string, optionally with clickable markdown_

### .userSettingsLinux(discordClickable)
> Goes to the user's linux (OS-specific; not always present) settings page  
> * Link format: `discord://-/settings/linux`  
> 
> | Parameter | Type | Optional | Default Value | Description |
> | --------- | ---- | -------- | ------------- | ----------- |
> | `discordClickable` | [Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) | ✔️ | `false` | If true, will build a link that will be clickable in Discord |
>
> **Returns:** [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)  
> _The URL as a string, optionally with clickable markdown_

### .userSettingsLocale(discordClickable)
> Goes to the user's locale (language) settings page  
> * Link format: `discord://-/settings/locale`  
> 
> | Parameter | Type | Optional | Default Value | Description |
> | --------- | ---- | -------- | ------------- | ----------- |
> | `discordClickable` | [Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) | ✔️ | `false` | If true, will build a link that will be clickable in Discord |
>
> **Returns:** [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)  
> _The URL as a string, optionally with clickable markdown_

### .userSettingsNotifications(discordClickable)
> Goes to the user's notifications settings page  
> * Link format: `discord://-/settings/notifications`  
> 
> | Parameter | Type | Optional | Default Value | Description |
> | --------- | ---- | -------- | ------------- | ----------- |
> | `discordClickable` | [Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) | ✔️ | `false` | If true, will build a link that will be clickable in Discord |
>
> **Returns:** [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)  
> _The URL as a string, optionally with clickable markdown_

### .userSettingsOverlay(discordClickable)
> Goes to the user's overlay settings page  
> * Link format: `discord://-/settings/overlay`  
> 
> | Parameter | Type | Optional | Default Value | Description |
> | --------- | ---- | -------- | ------------- | ----------- |
> | `discordClickable` | [Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) | ✔️ | `false` | If true, will build a link that will be clickable in Discord |
>
> **Returns:** [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)  
> _The URL as a string, optionally with clickable markdown_

### .userSettingsPremium(discordClickable)
> Goes to the specified guild's premium (nitro server boosts) settings page  
> * Link format: `discord://-/settings/premium`  
> 
> | Parameter | Type | Optional | Default Value | Description |
> | --------- | ---- | -------- | ------------- | ----------- |
> | `discordClickable` | [Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) | ✔️ | `false` | If true, will build a link that will be clickable in Discord |
>
> **Returns:** [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)  
> _The URL as a string, optionally with clickable markdown_

### .userSettingsPremiumGuildSubscription(discordClickable)
> Goes to the user's premium guild subscription (nitro server boosts) settings page  
> * Link format: `discord://-/settings/premium-guild-subscription`  
> 
> | Parameter | Type | Optional | Default Value | Description |
> | --------- | ---- | -------- | ------------- | ----------- |
> | `discordClickable` | [Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) | ✔️ | `false` | If true, will build a link that will be clickable in Discord |
>
> **Returns:** [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)  
> _The URL as a string, optionally with clickable markdown_

### .userSettingsPrivacyAndSafety(discordClickable)
> Goes to the user's privacy and safety settings page  
> * Link format: `discord://-/settings/privacy-and-safety`  
> 
> | Parameter | Type | Optional | Default Value | Description |
> | --------- | ---- | -------- | ------------- | ----------- |
> | `discordClickable` | [Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) | ✔️ | `false` | If true, will build a link that will be clickable in Discord |
>
> **Returns:** [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)  
> _The URL as a string, optionally with clickable markdown_

### .userSettingsProfileCustomization(discordClickable)
> Goes to the user's profile customization settings page  
> * Link format: `discord://-/settings/profile-customization`  
> 
> | Parameter | Type | Optional | Default Value | Description |
> | --------- | ---- | -------- | ------------- | ----------- |
> | `discordClickable` | [Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) | ✔️ | `false` | If true, will build a link that will be clickable in Discord |
>
> **Returns:** [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)  
> _The URL as a string, optionally with clickable markdown_

### .userSettingsRegisteredGames(discordClickable)
> Goes to the user's registered games settings page  
> * Link format: `discord://-/settings/registered-games`  
> 
> | Parameter | Type | Optional | Default Value | Description |
> | --------- | ---- | -------- | ------------- | ----------- |
> | `discordClickable` | [Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) | ✔️ | `false` | If true, will build a link that will be clickable in Discord |
>
> **Returns:** [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)  
> _The URL as a string, optionally with clickable markdown_

### .userSettingsStreamerMode(discordClickable)
> Goes to the user's streamer mode settings page  
> * Link format: `discord://-/settings/streamer-mode`  
> 
> | Parameter | Type | Optional | Default Value | Description |
> | --------- | ---- | -------- | ------------- | ----------- |
> | `discordClickable` | [Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) | ✔️ | `false` | If true, will build a link that will be clickable in Discord |
>
> **Returns:** [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)  
> _The URL as a string, optionally with clickable markdown_

### .userSettingsSubscriptions(discordClickable)
> Goes to the user's subscriptions settings page  
> * Link format: `discord://-/settings/subscriptions`  
> 
> | Parameter | Type | Optional | Default Value | Description |
> | --------- | ---- | -------- | ------------- | ----------- |
> | `discordClickable` | [Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) | ✔️ | `false` | If true, will build a link that will be clickable in Discord |
>
> **Returns:** [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)  
> _The URL as a string, optionally with clickable markdown_

### .userSettingsText(discordClickable)
> Goes to the user's text (text & images) settings page  
> * Link format: `discord://-/settings/text`  
> 
> | Parameter | Type | Optional | Default Value | Description |
> | --------- | ---- | -------- | ------------- | ----------- |
> | `discordClickable` | [Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) | ✔️ | `false` | If true, will build a link that will be clickable in Discord |
>
> **Returns:** [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)  
> _The URL as a string, optionally with clickable markdown_

### .userSettingsVoice(discordClickable)
> Goes to the user's voice (voice & video) settings page  
> * Link format: `discord://-/settings/voice`  
> 
> | Parameter | Type | Optional | Default Value | Description |
> | --------- | ---- | -------- | ------------- | ----------- |
> | `discordClickable` | [Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) | ✔️ | `false` | If true, will build a link that will be clickable in Discord |
>
> **Returns:** [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)  
> _The URL as a string, optionally with clickable markdown_

### .userSettingsWindows(discordClickable)
> Goes to the user's windows (OS-specific; not always present) settings page  
> * Link format: `discord://-/settings/windows`  
> 
> | Parameter | Type | Optional | Default Value | Description |
> | --------- | ---- | -------- | ------------- | ----------- |
> | `discordClickable` | [Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) | ✔️ | `false` | If true, will build a link that will be clickable in Discord |
>
> **Returns:** [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)  
> _The URL as a string, optionally with clickable markdown_

## Properties
### .baseURL 🔐
> The base URL to use for the protocol  
> **Type:** [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)
>
> _**Note:** This property is read-only._