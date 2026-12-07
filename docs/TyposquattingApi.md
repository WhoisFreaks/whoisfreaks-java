# TyposquattingApi

All URIs are relative to *https://api.whoisfreaks.com*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**subdomainTyposquatting**](TyposquattingApi.md#subdomainTyposquatting) | **GET** /v3.0/subdomains/typos | Subdomain Typosquatting Lookup |
| [**typosquatting**](TyposquattingApi.md#typosquatting) | **GET** /v3.0/domain/typos | Typosquatting Lookup |


<a id="subdomainTyposquatting"></a>
# **subdomainTyposquatting**
> TyposquatSubdomainsResponse subdomainTyposquatting(keyword, pattern, pageToken, fetchSize)

Subdomain Typosquatting Lookup

Find subdomains that carry a typo variant of a brand as one of their labels, such as login.paypa1.example.com. Phishing pages often hide the brand in the subdomain of an unrelated domain, so these hosts never show up in a domain typosquatting search. Pass either keyword or pattern, not both. 5 credits per page.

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
import com.whoisfreaks.client.api.TyposquattingApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://api.whoisfreaks.com");
    
    // Configure API key authorization: ApiKeyAuth
    ApiKeyAuth ApiKeyAuth = (ApiKeyAuth) defaultClient.getAuthentication("ApiKeyAuth");
    ApiKeyAuth.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //ApiKeyAuth.setApiKeyPrefix("Token");

    TyposquattingApi apiInstance = new TyposquattingApi(defaultClient);
    String keyword = "paypal"; // String | Brand or label to find typo variants for. 3 to 63 characters, letters, digits and hyphens, a single label with no dots, and it cannot start or end with a hyphen.
    String pattern = "paypa*"; // String | Wildcard search string, where '*' matches any characters and '?' matches one. At most 2 wildcards, at least 5 characters besides the wildcards, and no more than 63 characters in total.
    String pageToken = "pageToken_example"; // String | Token from nextPageToken in the previous response, needed from page 2 onward. Send it with the original keyword or pattern.
    Integer fetchSize = 100; // Integer | Subdomains per page. 100 when the parameter is left out, and values above 10000 are capped at 10000.
    try {
      TyposquatSubdomainsResponse result = apiInstance.subdomainTyposquatting(keyword, pattern, pageToken, fetchSize);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling TyposquattingApi#subdomainTyposquatting");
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
| **keyword** | **String**| Brand or label to find typo variants for. 3 to 63 characters, letters, digits and hyphens, a single label with no dots, and it cannot start or end with a hyphen. | [optional] |
| **pattern** | **String**| Wildcard search string, where &#39;*&#39; matches any characters and &#39;?&#39; matches one. At most 2 wildcards, at least 5 characters besides the wildcards, and no more than 63 characters in total. | [optional] |
| **pageToken** | **String**| Token from nextPageToken in the previous response, needed from page 2 onward. Send it with the original keyword or pattern. | [optional] |
| **fetchSize** | **Integer**| Subdomains per page. 100 when the parameter is left out, and values above 10000 are capped at 10000. | [optional] [default to 100] |

### Return type

[**TyposquatSubdomainsResponse**](TyposquatSubdomainsResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Successful response |  -  |
| **400** | Bad request |  -  |
| **401** | Invalid API key |  -  |
| **404** | Not found |  -  |
| **429** | Too many requests |  -  |

<a id="typosquatting"></a>
# **typosquatting**
> TyposquattingResponse typosquatting(keyword, pattern, pageToken)

Typosquatting Lookup

Find typo variants of a brand. 5 credits per page.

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
import com.whoisfreaks.client.api.TyposquattingApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://api.whoisfreaks.com");
    
    // Configure API key authorization: ApiKeyAuth
    ApiKeyAuth ApiKeyAuth = (ApiKeyAuth) defaultClient.getAuthentication("ApiKeyAuth");
    ApiKeyAuth.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //ApiKeyAuth.setApiKeyPrefix("Token");

    TyposquattingApi apiInstance = new TyposquattingApi(defaultClient);
    String keyword = "whoisfreaks"; // String | 
    String pattern = "whois*"; // String | 
    String pageToken = "pageToken_example"; // String | 
    try {
      TyposquattingResponse result = apiInstance.typosquatting(keyword, pattern, pageToken);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling TyposquattingApi#typosquatting");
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
| **keyword** | **String**|  | [optional] |
| **pattern** | **String**|  | [optional] |
| **pageToken** | **String**|  | [optional] |

### Return type

[**TyposquattingResponse**](TyposquattingResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Successful response |  -  |
| **400** | Bad request |  -  |
| **401** | Invalid API key |  -  |

