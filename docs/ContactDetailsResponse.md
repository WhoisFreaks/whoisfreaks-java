

# ContactDetailsResponse


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**domainName** | **String** | The hostname that was looked up, lowercased, with a leading www. removed and an internationalized name in its xn-- form. |  [optional] |
|**page** | **Integer** | The page returned, starting at 1. |  [optional] |
|**totalPages** | **Integer** | Number of pages for the contacts you asked for (all types, or only the type you passed), at up to 100 contacts per page. |  [optional] |
|**totalEmails** | **Integer** | Number of emails the site has. Left out when type is phone or fax. |  [optional] |
|**totalPhones** | **Integer** | Number of phone numbers the site has. Left out when type is email or fax. |  [optional] |
|**totalFaxes** | **Integer** | Number of fax numbers the site has. Left out when type is email or phone. |  [optional] |
|**contacts** | **List&lt;ContactDetail&gt;** | The site&#39;s contacts on this page. Without type, all three types are mixed in a fixed order, so paging never repeats or skips a contact. With type, they are ranked best first. |  [optional] |



