# DnsApi

All URIs are relative to *https://api.whoisfreaks.com*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**dnsBulk**](DnsApi.md#dnsBulk) | **POST** /v2.0/dns/bulk/live | Bulk DNS Lookup |
| [**dnsHistorical**](DnsApi.md#dnsHistorical) | **GET** /v2.0/dns/historical | Historical DNS Lookup |
| [**dnsHistoricalV22**](DnsApi.md#dnsHistoricalV22) | **GET** /v2.2/dns/historical | Historical DNS Lookup (v2.2) |
| [**dnsHistoricalV23**](DnsApi.md#dnsHistoricalV23) | **GET** /v2.3/dns/historical | Historical DNS Lookup (v2.3) |
| [**dnsLive**](DnsApi.md#dnsLive) | **GET** /v2.0/dns/live | Live DNS Lookup |
| [**dnsReverse**](DnsApi.md#dnsReverse) | **GET** /v2.1/dns/reverse | Reverse DNS Lookup |
| [**dnsReverseV22**](DnsApi.md#dnsReverseV22) | **GET** /v2.2/dns/reverse | Reverse DNS Lookup (v2.2) |
| [**dnsReverseV23**](DnsApi.md#dnsReverseV23) | **GET** /v2.3/dns/reverse | Reverse DNS Lookup (v2.3) |


<a id="dnsBulk"></a>
# **dnsBulk**
> BulkDnsResponse dnsBulk(type, dnsBulkRequest, format)

Bulk DNS Lookup

Up to 100 domains + 100 IPs in one request.

### Example
```java
// Import classes:
import com.whoisfreaks.client.ApiClient;
import com.whoisfreaks.client.ApiException;
import com.whoisfreaks.client.Configuration;
import com.whoisfreaks.client.auth.*;
import com.whoisfreaks.client.model.*;
import java.io.File;
import java.time.LocalDate;
import java.util.List;
import com.whoisfreaks.client.api.DnsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://api.whoisfreaks.com");
    
    // Configure API key authorization: ApiKeyAuth
    ApiKeyAuth ApiKeyAuth = (ApiKeyAuth) defaultClient.getAuthentication("ApiKeyAuth");
    ApiKeyAuth.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //ApiKeyAuth.setApiKeyPrefix("Token");

    DnsApi apiInstance = new DnsApi(defaultClient);
    String type = "all"; // String | 
    DnsBulkRequest dnsBulkRequest = new DnsBulkRequest(); // DnsBulkRequest | 
    String format = "json"; // String | 
    try {
      BulkDnsResponse result = apiInstance.dnsBulk(type, dnsBulkRequest, format);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling DnsApi#dnsBulk");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **type** | **String**|  | [default to all] |
| **dnsBulkRequest** | [**DnsBulkRequest**](DnsBulkRequest.md)|  | |
| **format** | **String**|  | [optional] [default to json] [enum: json, xml] |

### Return type

[**BulkDnsResponse**](BulkDnsResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Successful response |  -  |
| **4XX** | Error response (4XX) |  -  |

<a id="dnsHistorical"></a>
# **dnsHistorical**
> HistoricalDnsResponse dnsHistorical(domainName, type, page, format)

Historical DNS Lookup

All historical DNS records. 2 credits per page (100 records/page).

### Example
```java
// Import classes:
import com.whoisfreaks.client.ApiClient;
import com.whoisfreaks.client.ApiException;
import com.whoisfreaks.client.Configuration;
import com.whoisfreaks.client.auth.*;
import com.whoisfreaks.client.model.*;
import java.io.File;
import java.time.LocalDate;
import java.util.List;
import com.whoisfreaks.client.api.DnsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://api.whoisfreaks.com");
    
    // Configure API key authorization: ApiKeyAuth
    ApiKeyAuth ApiKeyAuth = (ApiKeyAuth) defaultClient.getAuthentication("ApiKeyAuth");
    ApiKeyAuth.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //ApiKeyAuth.setApiKeyPrefix("Token");

    DnsApi apiInstance = new DnsApi(defaultClient);
    String domainName = "whoisfreaks.com"; // String | 
    String type = "all"; // String | 
    Integer page = 1; // Integer | 
    String format = "json"; // String | 
    try {
      HistoricalDnsResponse result = apiInstance.dnsHistorical(domainName, type, page, format);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling DnsApi#dnsHistorical");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **domainName** | **String**|  | |
| **type** | **String**|  | [default to all] |
| **page** | **Integer**|  | [optional] [default to 1] |
| **format** | **String**|  | [optional] [default to json] [enum: json, xml] |

### Return type

[**HistoricalDnsResponse**](HistoricalDnsResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Successful response |  -  |
| **4XX** | Error response (4XX) |  -  |

<a id="dnsHistoricalV22"></a>
# **dnsHistoricalV22**
> HistoricalDnsResponseV22 dnsHistoricalV22(domainName, type, page, sort, sortBy, format)

Historical DNS Lookup (v2.2)

Same records as /v2.0/dns/historical, with two differences. Each entry reports firstSeen and lastSeen instead of queryTime, and the results can be sorted. 2 credits per page (100 records/page).

### Example
```java
// Import classes:
import com.whoisfreaks.client.ApiClient;
import com.whoisfreaks.client.ApiException;
import com.whoisfreaks.client.Configuration;
import com.whoisfreaks.client.auth.*;
import com.whoisfreaks.client.model.*;
import java.io.File;
import java.time.LocalDate;
import java.util.List;
import com.whoisfreaks.client.api.DnsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://api.whoisfreaks.com");
    
    // Configure API key authorization: ApiKeyAuth
    ApiKeyAuth ApiKeyAuth = (ApiKeyAuth) defaultClient.getAuthentication("ApiKeyAuth");
    ApiKeyAuth.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //ApiKeyAuth.setApiKeyPrefix("Token");

    DnsApi apiInstance = new DnsApi(defaultClient);
    String domainName = "whoisfreaks.com"; // String | Domain to look up.
    String type = "all"; // String | Comma separated DNS record types to return, for example A,MX,TXT. Defaults to all.
    Integer page = 1; // Integer | Page of results to return. Defaults to 1.
    String sort = "asc"; // String | Sort direction. Omit to leave the results unsorted.
    String sortBy = "firstSeen"; // String | Field to sort on. Only applies when sort is given.
    String format = "json"; // String | 
    try {
      HistoricalDnsResponseV22 result = apiInstance.dnsHistoricalV22(domainName, type, page, sort, sortBy, format);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling DnsApi#dnsHistoricalV22");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **domainName** | **String**| Domain to look up. | |
| **type** | **String**| Comma separated DNS record types to return, for example A,MX,TXT. Defaults to all. | [default to all] |
| **page** | **Integer**| Page of results to return. Defaults to 1. | [optional] [default to 1] |
| **sort** | **String**| Sort direction. Omit to leave the results unsorted. | [optional] [enum: asc, desc] |
| **sortBy** | **String**| Field to sort on. Only applies when sort is given. | [optional] [default to lastSeen] [enum: firstSeen, lastSeen] |
| **format** | **String**|  | [optional] [default to json] [enum: json, xml] |

### Return type

[**HistoricalDnsResponseV22**](HistoricalDnsResponseV22.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Successful response |  -  |
| **4XX** | Error response (4XX) |  -  |

<a id="dnsHistoricalV23"></a>
# **dnsHistoricalV23**
> HistoricalDnsResponseV22 dnsHistoricalV23(domainName, type, page, sort, sortBy, format)

Historical DNS Lookup (v2.3)

Same response as /v2.2/dns/historical. The difference is in error handling. Up to v2.2 a query that failed or ran past the server time limit still returned HTTP 200 with totalRecords 0, which was indistinguishable from a domain with no history. From v2.3 that case returns HTTP 408 instead. 2 credits per page (100 records/page).

### Example
```java
// Import classes:
import com.whoisfreaks.client.ApiClient;
import com.whoisfreaks.client.ApiException;
import com.whoisfreaks.client.Configuration;
import com.whoisfreaks.client.auth.*;
import com.whoisfreaks.client.model.*;
import java.io.File;
import java.time.LocalDate;
import java.util.List;
import com.whoisfreaks.client.api.DnsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://api.whoisfreaks.com");
    
    // Configure API key authorization: ApiKeyAuth
    ApiKeyAuth ApiKeyAuth = (ApiKeyAuth) defaultClient.getAuthentication("ApiKeyAuth");
    ApiKeyAuth.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //ApiKeyAuth.setApiKeyPrefix("Token");

    DnsApi apiInstance = new DnsApi(defaultClient);
    String domainName = "whoisfreaks.com"; // String | Domain to look up.
    String type = "all"; // String | Comma separated DNS record types to return, for example A,MX,TXT. Defaults to all.
    Integer page = 1; // Integer | Page of results to return. Defaults to 1.
    String sort = "asc"; // String | Sort direction. Omit to leave the results unsorted.
    String sortBy = "firstSeen"; // String | Field to sort on. Only applies when sort is given.
    String format = "json"; // String | 
    try {
      HistoricalDnsResponseV22 result = apiInstance.dnsHistoricalV23(domainName, type, page, sort, sortBy, format);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling DnsApi#dnsHistoricalV23");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **domainName** | **String**| Domain to look up. | |
| **type** | **String**| Comma separated DNS record types to return, for example A,MX,TXT. Defaults to all. | [default to all] |
| **page** | **Integer**| Page of results to return. Defaults to 1. | [optional] [default to 1] |
| **sort** | **String**| Sort direction. Omit to leave the results unsorted. | [optional] [enum: asc, desc] |
| **sortBy** | **String**| Field to sort on. Only applies when sort is given. | [optional] [default to lastSeen] [enum: firstSeen, lastSeen] |
| **format** | **String**|  | [optional] [default to json] [enum: json, xml] |

### Return type

[**HistoricalDnsResponseV22**](HistoricalDnsResponseV22.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Successful response |  -  |
| **408** | The query ran past the server time limit and was cancelled |  -  |
| **4XX** | Error response (4XX) |  -  |

<a id="dnsLive"></a>
# **dnsLive**
> DnsResponse dnsLive(type, domainName, ipAddress, format)

Live DNS Lookup

Real-time DNS record lookup. 1 credit per query.

### Example
```java
// Import classes:
import com.whoisfreaks.client.ApiClient;
import com.whoisfreaks.client.ApiException;
import com.whoisfreaks.client.Configuration;
import com.whoisfreaks.client.auth.*;
import com.whoisfreaks.client.model.*;
import java.io.File;
import java.time.LocalDate;
import java.util.List;
import com.whoisfreaks.client.api.DnsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://api.whoisfreaks.com");
    
    // Configure API key authorization: ApiKeyAuth
    ApiKeyAuth ApiKeyAuth = (ApiKeyAuth) defaultClient.getAuthentication("ApiKeyAuth");
    ApiKeyAuth.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //ApiKeyAuth.setApiKeyPrefix("Token");

    DnsApi apiInstance = new DnsApi(defaultClient);
    String type = "all"; // String | all or comma-separated: A,MX,NS,TXT,SOA,SPF,AAAA,CNAME
    String domainName = "whoisfreaks.com"; // String | 
    String ipAddress = "8.8.8.8"; // String | Use for PTR lookups
    String format = "json"; // String | 
    try {
      DnsResponse result = apiInstance.dnsLive(type, domainName, ipAddress, format);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling DnsApi#dnsLive");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **type** | **String**| all or comma-separated: A,MX,NS,TXT,SOA,SPF,AAAA,CNAME | [default to all] |
| **domainName** | **String**|  | [optional] |
| **ipAddress** | **String**| Use for PTR lookups | [optional] |
| **format** | **String**|  | [optional] [default to json] [enum: json, xml] |

### Return type

[**DnsResponse**](DnsResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Successful response |  -  |
| **401** | Invalid API key |  -  |
| **429** | Too many requests |  -  |

<a id="dnsReverse"></a>
# **dnsReverse**
> ReverseDnsResponse dnsReverse(value, type, exact, page, format, sort)

Reverse DNS Lookup

Search domains by IP or DNS value. 5 credits per page.

### Example
```java
// Import classes:
import com.whoisfreaks.client.ApiClient;
import com.whoisfreaks.client.ApiException;
import com.whoisfreaks.client.Configuration;
import com.whoisfreaks.client.auth.*;
import com.whoisfreaks.client.model.*;
import java.io.File;
import java.time.LocalDate;
import java.util.List;
import com.whoisfreaks.client.api.DnsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://api.whoisfreaks.com");
    
    // Configure API key authorization: ApiKeyAuth
    ApiKeyAuth ApiKeyAuth = (ApiKeyAuth) defaultClient.getAuthentication("ApiKeyAuth");
    ApiKeyAuth.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //ApiKeyAuth.setApiKeyPrefix("Token");

    DnsApi apiInstance = new DnsApi(defaultClient);
    String value = "8.8.8.8"; // String | IP, CIDR, or record value
    String type = "a"; // String | 
    Boolean exact = false; // Boolean | Set true to match value exactly. Defaults to false, where value is treated as a pattern and '*' matches any characters. Ignored for A and AAAA records, which always match the IP.
    Integer page = 1; // Integer | 
    String format = "json"; // String | 
    String sort = "asc"; // String | Sort direction. Omit to leave the results unsorted.
    try {
      ReverseDnsResponse result = apiInstance.dnsReverse(value, type, exact, page, format, sort);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling DnsApi#dnsReverse");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **value** | **String**| IP, CIDR, or record value | |
| **type** | **String**|  | [enum: a, mx, cname, ns, aaaa, txt, soa] |
| **exact** | **Boolean**| Set true to match value exactly. Defaults to false, where value is treated as a pattern and &#39;*&#39; matches any characters. Ignored for A and AAAA records, which always match the IP. | [optional] [default to false] |
| **page** | **Integer**|  | [optional] [default to 1] |
| **format** | **String**|  | [optional] [default to json] [enum: json, xml] |
| **sort** | **String**| Sort direction. Omit to leave the results unsorted. | [optional] [enum: asc, desc] |

### Return type

[**ReverseDnsResponse**](ReverseDnsResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Successful response |  -  |
| **4XX** | Error response (4XX) |  -  |

<a id="dnsReverseV22"></a>
# **dnsReverseV22**
> ReverseDnsResponseV22 dnsReverseV22(value, type, exact, page, sort, sortBy, format)

Reverse DNS Lookup (v2.2)

Same search as /v2.1/dns/reverse. Each entry reports firstSeen and lastSeen instead of queryTime, and the results can be sorted. 5 credits per page.

### Example
```java
// Import classes:
import com.whoisfreaks.client.ApiClient;
import com.whoisfreaks.client.ApiException;
import com.whoisfreaks.client.Configuration;
import com.whoisfreaks.client.auth.*;
import com.whoisfreaks.client.model.*;
import java.io.File;
import java.time.LocalDate;
import java.util.List;
import com.whoisfreaks.client.api.DnsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://api.whoisfreaks.com");
    
    // Configure API key authorization: ApiKeyAuth
    ApiKeyAuth ApiKeyAuth = (ApiKeyAuth) defaultClient.getAuthentication("ApiKeyAuth");
    ApiKeyAuth.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //ApiKeyAuth.setApiKeyPrefix("Token");

    DnsApi apiInstance = new DnsApi(defaultClient);
    String value = "8.8.8.8"; // String | IP, CIDR, or record value
    String type = "a"; // String | DNS record type to search by.
    Boolean exact = false; // Boolean | Set true to match value exactly. Defaults to false, where value is treated as a pattern and '*' matches any characters. Ignored for A and AAAA records, which always match the IP.
    Integer page = 1; // Integer | Page of results to return. Defaults to 1.
    String sort = "asc"; // String | Sort direction. Omit to leave the results unsorted.
    String sortBy = "firstSeen"; // String | Field to sort on. Only applies when sort is given.
    String format = "json"; // String | 
    try {
      ReverseDnsResponseV22 result = apiInstance.dnsReverseV22(value, type, exact, page, sort, sortBy, format);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling DnsApi#dnsReverseV22");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **value** | **String**| IP, CIDR, or record value | |
| **type** | **String**| DNS record type to search by. | [enum: a, mx, cname, ns, aaaa, txt, soa] |
| **exact** | **Boolean**| Set true to match value exactly. Defaults to false, where value is treated as a pattern and &#39;*&#39; matches any characters. Ignored for A and AAAA records, which always match the IP. | [optional] [default to false] |
| **page** | **Integer**| Page of results to return. Defaults to 1. | [optional] [default to 1] |
| **sort** | **String**| Sort direction. Omit to leave the results unsorted. | [optional] [enum: asc, desc] |
| **sortBy** | **String**| Field to sort on. Only applies when sort is given. | [optional] [default to lastSeen] [enum: firstSeen, lastSeen] |
| **format** | **String**|  | [optional] [default to json] [enum: json, xml] |

### Return type

[**ReverseDnsResponseV22**](ReverseDnsResponseV22.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Successful response |  -  |
| **4XX** | Error response (4XX) |  -  |

<a id="dnsReverseV23"></a>
# **dnsReverseV23**
> ReverseDnsResponseV23 dnsReverseV23(value, type, exact, page, sort, sortBy, format)

Reverse DNS Lookup (v2.3)

Same search as /v2.2/dns/reverse, with a bounded total. Counting every match of a broad search can take minutes, so from v2.3 the count stops at 10,000 and totalRecordsCapped reports whether it did. When totalRecordsCapped is true the real total is higher than totalRecords and totalPages is capped with it. Earlier versions still return the exact total. A query that runs past the server time limit returns HTTP 408. 5 credits per page.

### Example
```java
// Import classes:
import com.whoisfreaks.client.ApiClient;
import com.whoisfreaks.client.ApiException;
import com.whoisfreaks.client.Configuration;
import com.whoisfreaks.client.auth.*;
import com.whoisfreaks.client.model.*;
import java.io.File;
import java.time.LocalDate;
import java.util.List;
import com.whoisfreaks.client.api.DnsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://api.whoisfreaks.com");
    
    // Configure API key authorization: ApiKeyAuth
    ApiKeyAuth ApiKeyAuth = (ApiKeyAuth) defaultClient.getAuthentication("ApiKeyAuth");
    ApiKeyAuth.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //ApiKeyAuth.setApiKeyPrefix("Token");

    DnsApi apiInstance = new DnsApi(defaultClient);
    String value = "8.8.8.8"; // String | IP, CIDR, or record value
    String type = "a"; // String | DNS record type to search by.
    Boolean exact = false; // Boolean | Set true to match value exactly. Defaults to false, where value is treated as a pattern and '*' matches any characters. Ignored for A and AAAA records, which always match the IP.
    Integer page = 1; // Integer | Page of results to return. Defaults to 1.
    String sort = "asc"; // String | Sort direction. Omit to leave the results unsorted.
    String sortBy = "firstSeen"; // String | Field to sort on. Only applies when sort is given.
    String format = "json"; // String | 
    try {
      ReverseDnsResponseV23 result = apiInstance.dnsReverseV23(value, type, exact, page, sort, sortBy, format);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling DnsApi#dnsReverseV23");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **value** | **String**| IP, CIDR, or record value | |
| **type** | **String**| DNS record type to search by. | [enum: a, mx, cname, ns, aaaa, txt, soa] |
| **exact** | **Boolean**| Set true to match value exactly. Defaults to false, where value is treated as a pattern and &#39;*&#39; matches any characters. Ignored for A and AAAA records, which always match the IP. | [optional] [default to false] |
| **page** | **Integer**| Page of results to return. Defaults to 1. | [optional] [default to 1] |
| **sort** | **String**| Sort direction. Omit to leave the results unsorted. | [optional] [enum: asc, desc] |
| **sortBy** | **String**| Field to sort on. Only applies when sort is given. | [optional] [default to lastSeen] [enum: firstSeen, lastSeen] |
| **format** | **String**|  | [optional] [default to json] [enum: json, xml] |

### Return type

[**ReverseDnsResponseV23**](ReverseDnsResponseV23.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Successful response |  -  |
| **408** | The query ran past the server time limit and was cancelled |  -  |
| **4XX** | Error response (4XX) |  -  |

