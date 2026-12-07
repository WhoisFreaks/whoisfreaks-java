

# TyposquatSubdomain


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**subdomain** | **String** | The matching hostname. |  [optional] |
|**domain** | **String** | The registrable domain the subdomain belongs to. |  [optional] |
|**status** | [**StatusEnum**](#StatusEnum) | Whether the subdomain is still resolving. |  [optional] |
|**firstSeen** | **String** | Date the subdomain was first seen, in YYYY-MM-DD format. |  [optional] |
|**lastSeen** | **String** | Date the subdomain was last seen, in YYYY-MM-DD format. |  [optional] |
|**inactiveFrom** | **String** | Date the subdomain stopped resolving, absent while it is active. |  [optional] |



## Enum: StatusEnum

| Name | Value |
|---- | -----|
| ACTIVE | &quot;active&quot; |
| INACTIVE | &quot;inactive&quot; |



