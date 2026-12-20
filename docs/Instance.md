

# Instance

* `hidden` field is only present if InstanceType is `hidden` aka \"Friends+\", and is instance creator. * `friends` field is only present if InstanceType is `friends` aka \"Friends\", and is instance creator. * `private` field is only present if InstanceType is `private` aka \"Invite\" or \"Invite+\", and is instance creator.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**accessType** | **String** | &#x60;type&#x60;, &#x60;groupAccessType&#x60; and &#x60;canRequestInvite&#x60; folded into one value.  | &#x60;type&#x60; | &#x60;groupAccessType&#x60; | &#x60;canRequestInvite&#x60; | &#x60;accessType&#x60; | | --- | --- | --- | --- | | &#x60;public&#x60; | | | &#x60;public&#x60; | | &#x60;friends&#x60; | | | &#x60;friends&#x60; | | &#x60;hidden&#x60; | | | &#x60;friendsPlus&#x60; | | &#x60;private&#x60; | | &#x60;false&#x60; | &#x60;invite&#x60; | | &#x60;private&#x60; | | &#x60;true&#x60; | &#x60;invitePlus&#x60; | | &#x60;group&#x60; | &#x60;public&#x60; | | &#x60;groupPublic&#x60; | | &#x60;group&#x60; | &#x60;plus&#x60; | | &#x60;groupPlus&#x60; | | &#x60;group&#x60; | &#x60;members&#x60; | | &#x60;group&#x60; | |  |
|**active** | **Boolean** |  |  [optional] |
|**ageGate** | **Boolean** |  |  [optional] |
|**calendarEntryId** | **String** |  |  [optional] |
|**canRequestInvite** | **Boolean** |  |  [optional] |
|**capacity** | **Integer** |  |  [optional] |
|**categoryId** | **String** |  |  [optional] |
|**clientNumber** | **String** | Always returns \&quot;unknown\&quot;. |  |
|**closedAt** | **OffsetDateTime** |  |  [optional] |
|**contentSettings** | [**InstanceContentSettings**](InstanceContentSettings.md) |  |  [optional] |
|**creationLanguages** | **List&lt;String&gt;** | The &#x60;languages&#x60; the instance was created with. |  [optional] |
|**creatorId** | **String** | A users unique ID, usually in the form of &#x60;usr_c1644b5b-3ca4-45b4-97c6-a2a0de70d469&#x60;. Legacy players can have old IDs in the form of &#x60;8JoV9XEdpo&#x60;. The ID can never be changed. |  [optional] |
|**description** | **String** |  |  [optional] |
|**disabledPropAbilities** | **List&lt;String&gt;** |  |  [optional] |
|**displayName** | **String** |  |  [optional] |
|**displayVibeId** | **String** |  |  [optional] |
|**dominantLanguage** | **String** | Empty while the instance has no users. |  [optional] |
|**friendIcons** | **List&lt;String&gt;** | The &#x60;iconUrl&#x60; of each entry in &#x60;friendOccupants&#x60;, in the same order. |  [optional] |
|**friendOccupants** | [**List&lt;InstanceFriendOccupant&gt;**](InstanceFriendOccupant.md) |  |  [optional] |
|**friends** | **String** | A users unique ID, usually in the form of &#x60;usr_c1644b5b-3ca4-45b4-97c6-a2a0de70d469&#x60;. Legacy players can have old IDs in the form of &#x60;8JoV9XEdpo&#x60;. The ID can never be changed. |  [optional] |
|**full** | **Boolean** |  |  |
|**gameServerVersion** | **Integer** |  |  [optional] |
|**groupAccessType** | **GroupAccessType** |  |  [optional] |
|**hardClose** | **Boolean** |  |  [optional] |
|**hasCapacityForYou** | **Boolean** |  |  [optional] |
|**hidden** | **String** | A users unique ID, usually in the form of &#x60;usr_c1644b5b-3ca4-45b4-97c6-a2a0de70d469&#x60;. Legacy players can have old IDs in the form of &#x60;8JoV9XEdpo&#x60;. The ID can never be changed. |  [optional] |
|**hypeTrain** | [**InstanceHypeTrain**](InstanceHypeTrain.md) |  |  [optional] |
|**id** | **String** | InstanceID can be \&quot;offline\&quot; on User profiles if you are not friends with that user and \&quot;private\&quot; if you are friends and user is in private instance. |  |
|**instanceId** | **String** | InstanceID can be \&quot;offline\&quot; on User profiles if you are not friends with that user and \&quot;private\&quot; if you are friends and user is in private instance. |  |
|**instancePersistenceEnabled** | **Boolean** |  |  [optional] |
|**languageRatio** | **Map&lt;String, Object&gt;** |  |  [optional] |
|**languages** | **List&lt;String&gt;** | The keys of languageRatio, ordered by their share of the instance. |  [optional] |
|**languagesIso639** | **List&lt;String&gt;** |  |  [optional] |
|**location** | **String** | Represents a unique location, consisting of a world identifier and an instance identifier, or \&quot;offline\&quot; if the user is not on your friends list. |  |
|**minimumAvatarPerformance** | **String** |  |  [optional] |
|**nUsers** | **Integer** |  |  |
|**name** | **String** |  |  |
|**nonce** | **String** |  |  [optional] |
|**ownerId** | **String** | A groupId if the instance type is \&quot;group\&quot;, null if instance type is public, or a userId otherwise |  [optional] |
|**permanent** | **Boolean** |  |  |
|**photonRegion** | **Region** |  |  |
|**platforms** | [**InstancePlatforms**](InstancePlatforms.md) |  |  |
|**playerPersistenceEnabled** | **Boolean** |  |  [optional] |
|**_private** | **String** | A users unique ID, usually in the form of &#x60;usr_c1644b5b-3ca4-45b4-97c6-a2a0de70d469&#x60;. Legacy players can have old IDs in the form of &#x60;8JoV9XEdpo&#x60;. The ID can never be changed. |  [optional] |
|**queueEnabled** | **Boolean** |  |  |
|**queueSize** | **Integer** |  |  |
|**recommendedCapacity** | **Integer** |  |  |
|**region** | **InstanceRegion** |  |  |
|**roleRestricted** | **Boolean** |  |  [optional] |
|**secureName** | **String** |  |  |
|**shortName** | **String** |  |  [optional] |
|**strict** | **Boolean** |  |  |
|**tags** | **List&lt;String&gt;** | The tags array on Instances usually contain the language tags of the people in the instance.  |  |
|**type** | **InstanceType** |  |  |
|**userCount** | **Integer** |  |  |
|**userIcons** | **List&lt;String&gt;** |  |  [optional] |
|**users** | [**List&lt;LimitedUserInstance&gt;**](LimitedUserInstance.md) | The users field is present on instances created by the requesting user. |  [optional] |
|**vibeIds** | **List&lt;String&gt;** |  |  [optional] |
|**world** | [**World**](World.md) |  |  |
|**worldId** | **String** | WorldID be \&quot;offline\&quot; on User profiles if you are not friends with that user. |  |



