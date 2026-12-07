

# SignupFraudDomainReputation

Summary of the Domain Reputation API for this domain. Absent when the lookup was skipped or did not answer in time.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**verdict** | **String** | Domain Reputation verdict. |  [optional] |
|**severity** | **String** | Severity of the main threat. |  [optional] |
|**confidence** | **BigDecimal** | Confidence of the verdict, 0 to 1. |  [optional] |
|**trustScore** | **Integer** | 0 to 100; higher is more trustworthy. |  [optional] |
|**trustBand** | **String** | Band of trust_score. |  [optional] |
|**isDga** | **Boolean** | The name looks algorithmically generated. |  [optional] |
|**dgaScore** | **BigDecimal** | 0 to 1 DGA likelihood. |  [optional] |
|**threatTypes** | **List&lt;String&gt;** | Threat categories matched, such as phishing or spam. |  [optional] |
|**pivotMatches** | **List&lt;SignupFraudDomainReputationPivotMatchesInner&gt;** | Infrastructure shared with known malicious domains. |  [optional] |
|**recommendedAction** | **String** | Domain Reputation&#39;s own recommendation. |  [optional] |
|**deliverabilityScore** | **Integer** | Email setup score, 0 to 100. |  [optional] |
|**deliverabilityGrade** | **String** | Grade of deliverability_score. |  [optional] |
|**dkimFound** | **Boolean** | A DKIM selector was found. |  [optional] |
|**whyFlagged** | **List&lt;String&gt;** | Human-readable reasons from Domain Reputation. |  [optional] |



