# WhoisApi

All URIs are relative to *https://api.whoisfreaks.com*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**bulkWhois**](WhoisApi.md#bulkWhois) | **POST** /v2.0/bulkwhois/live | Bulk WHOIS Lookup |
| [**whoisHistory**](WhoisApi.md#whoisHistory) | **GET** /v2.0/whois/history | Historical WHOIS records for a domain |
| [**whoisLive**](WhoisApi.md#whoisLive) | **GET** /v2.0/whois/live | Live WHOIS Lookup |
| [**whoisReverse**](WhoisApi.md#whoisReverse) | **GET** /v2.0/whois/reverse | Reverse WHOIS lookup by keyword, email, owner or company |
| [**whoisReverseCount**](WhoisApi.md#whoisReverseCount) | **GET** /v2.0/whois/reverse/count | Count reverse WHOIS matches |
| [**whoisReverseV3**](WhoisApi.md#whoisReverseV3) | **GET** /v3.0/whois/reverse | Reverse WHOIS lookup by email (v3.0) |


<a id="bulkWhois"></a>
# **bulkWhois**
> BulkWhoisResponse bulkWhois(bulkWhoisRequest, format)

Bulk WHOIS Lookup

Up to 100 domains in one request. 1 credit per successful domain.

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
import com.whoisfreaks.client.api.WhoisApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://api.whoisfreaks.com");
    
    // Configure API key authorization: ApiKeyAuth
    ApiKeyAuth ApiKeyAuth = (ApiKeyAuth) defaultClient.getAuthentication("ApiKeyAuth");
    ApiKeyAuth.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //ApiKeyAuth.setApiKeyPrefix("Token");

    WhoisApi apiInstance = new WhoisApi(defaultClient);
    BulkWhoisRequest bulkWhoisRequest = new BulkWhoisRequest(); // BulkWhoisRequest | 
    String format = "json"; // String | 
    try {
      BulkWhoisResponse result = apiInstance.bulkWhois(bulkWhoisRequest, format);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling WhoisApi#bulkWhois");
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
| **bulkWhoisRequest** | [**BulkWhoisRequest**](BulkWhoisRequest.md)|  | |
| **format** | **String**|  | [optional] [default to json] [enum: json, xml] |

### Return type

[**BulkWhoisResponse**](BulkWhoisResponse.md)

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

<a id="whoisHistory"></a>
# **whoisHistory**
> WhoisHistoricalResponse whoisHistory(domainName, format)

Historical WHOIS records for a domain

Every WHOIS record captured for the domain since 1986, in one response (no pagination). Cost 2 credits.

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
import com.whoisfreaks.client.api.WhoisApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://api.whoisfreaks.com");
    
    // Configure API key authorization: ApiKeyAuth
    ApiKeyAuth ApiKeyAuth = (ApiKeyAuth) defaultClient.getAuthentication("ApiKeyAuth");
    ApiKeyAuth.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //ApiKeyAuth.setApiKeyPrefix("Token");

    WhoisApi apiInstance = new WhoisApi(defaultClient);
    String domainName = "whoisfreaks.com"; // String | Domain to fetch historical WHOIS records for
    String format = "json"; // String | 
    try {
      WhoisHistoricalResponse result = apiInstance.whoisHistory(domainName, format);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling WhoisApi#whoisHistory");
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
| **domainName** | **String**| Domain to fetch historical WHOIS records for | |
| **format** | **String**|  | [optional] [enum: json, xml] |

### Return type

[**WhoisHistoricalResponse**](WhoisHistoricalResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Historical WHOIS records |  -  |

<a id="whoisLive"></a>
# **whoisLive**
> WhoisResponse whoisLive(domainName, format)

Live WHOIS Lookup

Real-time WHOIS lookup from authoritative servers. Cost 1 credit.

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
import com.whoisfreaks.client.api.WhoisApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://api.whoisfreaks.com");
    
    // Configure API key authorization: ApiKeyAuth
    ApiKeyAuth ApiKeyAuth = (ApiKeyAuth) defaultClient.getAuthentication("ApiKeyAuth");
    ApiKeyAuth.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //ApiKeyAuth.setApiKeyPrefix("Token");

    WhoisApi apiInstance = new WhoisApi(defaultClient);
    String domainName = "whoisfreaks.com"; // String | 
    String format = "json"; // String | 
    try {
      WhoisResponse result = apiInstance.whoisLive(domainName, format);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling WhoisApi#whoisLive");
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
| **format** | **String**|  | [optional] [default to json] [enum: json, xml] |

### Return type

[**WhoisResponse**](WhoisResponse.md)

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
| **404** | Not found |  -  |
| **429** | Too many requests |  -  |

<a id="whoisReverse"></a>
# **whoisReverse**
> ReverseWhoisResponse whoisReverse(keyword, page, format, email, owner, company, mode, exact)

Reverse WHOIS lookup by keyword, email, owner or company

Find every domain whose WHOIS record carries a keyword, email, owner name or company. Pass exactly one of keyword, email, owner or company. Results are paginated 100 domains per page.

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
import com.whoisfreaks.client.api.WhoisApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://api.whoisfreaks.com");
    
    // Configure API key authorization: ApiKeyAuth
    ApiKeyAuth ApiKeyAuth = (ApiKeyAuth) defaultClient.getAuthentication("ApiKeyAuth");
    ApiKeyAuth.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //ApiKeyAuth.setApiKeyPrefix("Token");

    WhoisApi apiInstance = new WhoisApi(defaultClient);
    String keyword = "whoisfreaks"; // String | Domain keyword to search for. Matches every domain that contains it unless exact is true.
    Integer page = 1; // Integer | Page number
    String format = "json"; // String | 
    String email = "email_example"; // String | Email address in the WHOIS record, matched exactly or as a regex.
    String owner = "owner_example"; // String | Owner (registrant) name in the WHOIS record. Matched as a phrase unless exact is true.
    String company = "company_example"; // String | Company name in the WHOIS record. Matched as a phrase unless exact is true.
    String mode = "default"; // String | default returns each full WHOIS record. mini returns only num, domain_name, create_date, update_date, expiry_date and the registrant's name, email and company_name.
    Boolean exact = false; // Boolean | Set true to match keyword, owner or company exactly. Defaults to false.
    try {
      ReverseWhoisResponse result = apiInstance.whoisReverse(keyword, page, format, email, owner, company, mode, exact);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling WhoisApi#whoisReverse");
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
| **keyword** | **String**| Domain keyword to search for. Matches every domain that contains it unless exact is true. | [optional] |
| **page** | **Integer**| Page number | [optional] |
| **format** | **String**|  | [optional] [enum: json, xml] |
| **email** | **String**| Email address in the WHOIS record, matched exactly or as a regex. | [optional] |
| **owner** | **String**| Owner (registrant) name in the WHOIS record. Matched as a phrase unless exact is true. | [optional] |
| **company** | **String**| Company name in the WHOIS record. Matched as a phrase unless exact is true. | [optional] |
| **mode** | **String**| default returns each full WHOIS record. mini returns only num, domain_name, create_date, update_date, expiry_date and the registrant&#39;s name, email and company_name. | [optional] [default to default] [enum: default, mini] |
| **exact** | **Boolean**| Set true to match keyword, owner or company exactly. Defaults to false. | [optional] [default to false] |

### Return type

[**ReverseWhoisResponse**](ReverseWhoisResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Reverse WHOIS results (paginated) |  -  |

<a id="whoisReverseCount"></a>
# **whoisReverseCount**
> ReverseWhoisCountResponse whoisReverseCount(keyword, email, owner, company, mode, exact, includes, format)

Count reverse WHOIS matches

Count the domains a reverse WHOIS search by keyword, email, owner or company would return, without fetching them. Pass exactly one of keyword, email, owner or company. Above 500,000 matches the count is an estimate. 5 credits per call.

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
import com.whoisfreaks.client.api.WhoisApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://api.whoisfreaks.com");
    
    // Configure API key authorization: ApiKeyAuth
    ApiKeyAuth ApiKeyAuth = (ApiKeyAuth) defaultClient.getAuthentication("ApiKeyAuth");
    ApiKeyAuth.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //ApiKeyAuth.setApiKeyPrefix("Token");

    WhoisApi apiInstance = new WhoisApi(defaultClient);
    String keyword = "whoisfreaks"; // String | Domain keyword to search for. Matches every domain that contains it unless exact is true.
    String email = "email_example"; // String | Email address in the WHOIS record, matched exactly or with * as a wildcard.
    String owner = "owner_example"; // String | Owner (registrant) name in the WHOIS record. Matched as a phrase unless exact is true.
    String company = "company_example"; // String | Company name in the WHOIS record. Matched as a phrase unless exact is true.
    String mode = "default"; // String | Count with the same matching as the default or mini reverse WHOIS mode. In mini mode an email search looks in the registrant contact only.
    Boolean exact = false; // Boolean | Set true to match keyword, owner or company exactly. Defaults to false.
    String includes = "registrant"; // String | Contact types an email search looks in: a comma-separated list of registrant, technical, admin and billing, or all. Defaults to registrant. Not available with mode=mini.
    String format = "json"; // String | 
    try {
      ReverseWhoisCountResponse result = apiInstance.whoisReverseCount(keyword, email, owner, company, mode, exact, includes, format);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling WhoisApi#whoisReverseCount");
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
| **keyword** | **String**| Domain keyword to search for. Matches every domain that contains it unless exact is true. | [optional] |
| **email** | **String**| Email address in the WHOIS record, matched exactly or with * as a wildcard. | [optional] |
| **owner** | **String**| Owner (registrant) name in the WHOIS record. Matched as a phrase unless exact is true. | [optional] |
| **company** | **String**| Company name in the WHOIS record. Matched as a phrase unless exact is true. | [optional] |
| **mode** | **String**| Count with the same matching as the default or mini reverse WHOIS mode. In mini mode an email search looks in the registrant contact only. | [optional] [default to default] [enum: default, mini] |
| **exact** | **Boolean**| Set true to match keyword, owner or company exactly. Defaults to false. | [optional] [default to false] |
| **includes** | **String**| Contact types an email search looks in: a comma-separated list of registrant, technical, admin and billing, or all. Defaults to registrant. Not available with mode&#x3D;mini. | [optional] [default to registrant] |
| **format** | **String**|  | [optional] [default to json] [enum: json, xml] |

### Return type

[**ReverseWhoisCountResponse**](ReverseWhoisCountResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Number of matching domains |  -  |
| **4XX** | Error response (4XX) |  -  |

<a id="whoisReverseV3"></a>
# **whoisReverseV3**
> ReverseWhoisV3Response whoisReverseV3(email, includes, pageToken, format)

Reverse WHOIS lookup by email (v3.0)

Find every domain whose WHOIS contacts carry an email address, from the search index. Results come 50 domains per page; pass nextPageToken from one response as pageToken to get the next page. totalRecords is approximate. 5 credits per page.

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
import com.whoisfreaks.client.api.WhoisApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://api.whoisfreaks.com");
    
    // Configure API key authorization: ApiKeyAuth
    ApiKeyAuth ApiKeyAuth = (ApiKeyAuth) defaultClient.getAuthentication("ApiKeyAuth");
    ApiKeyAuth.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //ApiKeyAuth.setApiKeyPrefix("Token");

    WhoisApi apiInstance = new WhoisApi(defaultClient);
    String email = "admin@example.com"; // String | Email address to search for, matched exactly or with * as a wildcard.
    String includes = "registrant"; // String | Contact types an email search looks in: a comma-separated list of registrant, technical, admin and billing, or all. Defaults to registrant.
    String pageToken = "pageToken_example"; // String | nextPageToken from the previous response. Leave out for the first page.
    String format = "json"; // String | 
    try {
      ReverseWhoisV3Response result = apiInstance.whoisReverseV3(email, includes, pageToken, format);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling WhoisApi#whoisReverseV3");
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
| **email** | **String**| Email address to search for, matched exactly or with * as a wildcard. | |
| **includes** | **String**| Contact types an email search looks in: a comma-separated list of registrant, technical, admin and billing, or all. Defaults to registrant. | [optional] [default to registrant] |
| **pageToken** | **String**| nextPageToken from the previous response. Leave out for the first page. | [optional] |
| **format** | **String**|  | [optional] [default to json] [enum: json, xml] |

### Return type

[**ReverseWhoisV3Response**](ReverseWhoisV3Response.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Reverse WHOIS results (cursor paginated) |  -  |
| **4XX** | Error response (4XX) |  -  |

