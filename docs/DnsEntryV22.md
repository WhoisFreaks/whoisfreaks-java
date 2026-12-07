

# DnsEntryV22

DNS entry as returned from v2.2 onwards. The single queryTime of earlier versions is replaced by the firstSeen and lastSeen pair.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**domainName** | **String** |  |  [optional] |
|**ipAddress** | **String** |  |  [optional] |
|**firstSeen** | **String** | Date the record was first observed (yyyy-MM-dd) |  [optional] |
|**lastSeen** | **String** | Date the record was last observed (yyyy-MM-dd) |  [optional] |
|**status** | **Boolean** |  |  [optional] |
|**domainRegistered** | **Boolean** |  |  [optional] |
|**dnsTypes** | **Object** |  |  [optional] |
|**dnsRecords** | **List&lt;DnsRecord&gt;** |  |  [optional] |



