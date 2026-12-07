

# ReverseWhoisV3Response


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**status** | **Boolean** |  |  [optional] |
|**totalRecords** | **Long** | Approximate number of distinct matching domains |  [optional] |
|**currentPage** | **Long** |  |  [optional] |
|**totalPages** | **Long** |  |  [optional] |
|**hasNextPage** | **Boolean** | True when nextPageToken is set. The page after the last full page can come back empty. |  [optional] |
|**nextPageToken** | **String** | Pass as pageToken to get the next page |  [optional] |
|**data** | [**List&lt;WhoisRecordV3&gt;**](WhoisRecordV3.md) |  |  [optional] |



