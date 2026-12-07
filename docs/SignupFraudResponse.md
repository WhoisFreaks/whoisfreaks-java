

# SignupFraudResponse


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**requestId** | **String** | ID of this check. Quote it when you contact support about a result. |  [optional] |
|**verdict** | [**VerdictEnum**](#VerdictEnum) | The decision for this signup. allow: let it through. review: add a step (email verification, CAPTCHA, phone check, or hold free credits). block: refuse it, or create the account without trial credits. |  [optional] |
|**riskScore** | **Integer** | Sum of the weights of the reasons that fired, capped to 0 to 100. Hard-block reasons set it to 100. |  [optional] |
|**riskLevel** | [**RiskLevelEnum**](#RiskLevelEnum) | low (0 to 39), medium (40 to 69) or high (70 to 100). |  [optional] |
|**reasons** | **List&lt;SignupFraudReason&gt;** | Every signal that fired, hard blocks first, then by weight. Empty when nothing fired. |  [optional] |
|**email** | **SignupFraudEmail** |  |  [optional] |
|**domain** | **SignupFraudDomain** |  |  [optional] |
|**ip** | **SignupFraudIp** |  |  [optional] |



## Enum: VerdictEnum

| Name | Value |
|---- | -----|
| ALLOW | &quot;allow&quot; |
| REVIEW | &quot;review&quot; |
| BLOCK | &quot;block&quot; |



## Enum: RiskLevelEnum

| Name | Value |
|---- | -----|
| LOW | &quot;low&quot; |
| MEDIUM | &quot;medium&quot; |
| HIGH | &quot;high&quot; |



