

# InventoryItem


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**acquisition** | **String** |  |  [optional] |
|**attribution** | [**GlobalInventoryItemAttribution**](GlobalInventoryItemAttribution.md) |  |  [optional] |
|**collections** | **List&lt;String&gt;** |  |  |
|**createdAt** | **OffsetDateTime** |  |  |
|**defaultAttributes** | [**Map&lt;String, InventoryDefaultAttributesValue&gt;**](InventoryDefaultAttributesValue.md) |  |  |
|**description** | **String** |  |  |
|**equipSlot** | **String** |  |  [optional] |
|**equipSlots** | **List&lt;String&gt;** |  |  [optional] |
|**expiryDate** | **OffsetDateTime** |  |  [optional] |
|**flags** | **List&lt;String&gt;** |  |  |
|**holderId** | **String** | A users unique ID, usually in the form of &#x60;usr_c1644b5b-3ca4-45b4-97c6-a2a0de70d469&#x60;. Legacy players can have old IDs in the form of &#x60;8JoV9XEdpo&#x60;. The ID can never be changed. |  |
|**id** | **String** |  |  |
|**imageUrl** | **String** |  |  |
|**isArchived** | **Boolean** |  |  |
|**isSeen** | **Boolean** |  |  |
|**itemType** | **String** |  |  |
|**itemTypeLabel** | **String** |  |  |
|**lastEquipped** | **Map&lt;String, Object&gt;** |  |  [optional] |
|**lastEquippedAt** | **OffsetDateTime** |  |  [optional] |
|**metadata** | [**InventoryMetadata**](InventoryMetadata.md) |  |  |
|**name** | **String** |  |  |
|**quantifiable** | **Boolean** |  |  |
|**tags** | **List&lt;String&gt;** |  |  |
|**templateId** | **String** |  |  |
|**templateCreatedAt** | **OffsetDateTime** |  |  |
|**templateUpdatedAt** | **OffsetDateTime** |  |  |
|**updatedAt** | **OffsetDateTime** |  |  |
|**userAttributes** | [**InventoryUserAttributes**](InventoryUserAttributes.md) |  |  |
|**validateUserAttributes** | **Boolean** |  |  |



