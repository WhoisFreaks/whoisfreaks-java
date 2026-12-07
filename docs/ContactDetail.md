

# ContactDetail


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**type** | [**TypeEnum**](#TypeEnum) | What the value is. |  [optional] |
|**value** | **String** | The email address in lowercase, or the phone or fax number in E.164 form. |  [optional] |
|**sourcePage** | **URI** | A page of the site the value was found on. |  [optional] |
|**firstSeen** | **LocalDate** | Date of the first crawl the value was seen in. |  [optional] |
|**lastSeen** | **LocalDate** | Date of the latest crawl the value was seen in. An old date means the site may no longer show it. |  [optional] |



## Enum: TypeEnum

| Name | Value |
|---- | -----|
| EMAIL | &quot;email&quot; |
| PHONE | &quot;phone&quot; |
| FAX | &quot;fax&quot; |



