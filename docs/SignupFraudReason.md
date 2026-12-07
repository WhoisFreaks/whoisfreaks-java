

# SignupFraudReason


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**code** | **String** | Stable identifier your systems can key off, e.g. tor_network or disposable_domain. |  [optional] |
|**severity** | [**SeverityEnum**](#SeverityEnum) | critical for hard blocks; otherwise from the weight: high (30 or more), medium (15 to 29), low (1 to 14), info (0 or negative). |  [optional] |
|**weight** | **Integer** | Points this reason adds to risk_score. Negative for trust signals; 100 for hard blocks. |  [optional] |
|**description** | **String** | Plain-English explanation of the code. |  [optional] |
|**evidence** | **String** | The data behind the reason, such as the domain&#39;s creation date or the IP. Omitted when there is nothing to show. |  [optional] |



## Enum: SeverityEnum

| Name | Value |
|---- | -----|
| CRITICAL | &quot;critical&quot; |
| HIGH | &quot;high&quot; |
| MEDIUM | &quot;medium&quot; |
| LOW | &quot;low&quot; |
| INFO | &quot;info&quot; |



