

# ReverseDnsResponseV23


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**totalRecords** | **Integer** | Matching records. When totalRecordsCapped is true this is the cap, not the real total. |  [optional] |
|**totalRecordsCapped** | **Boolean** | True when counting stopped at the 10,000 cap, so the real total is higher. Present from v2.3 only. |  [optional] |
|**totalPages** | **Integer** |  |  [optional] |
|**currentPage** | **Integer** |  |  [optional] |
|**reverseDnsRecords** | **List&lt;DnsEntryV22&gt;** |  |  [optional] |



