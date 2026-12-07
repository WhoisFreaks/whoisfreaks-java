# DatabasesStreamingApi

All URIs are relative to *https://api.whoisfreaks.com*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**streamDomainerCctld**](DatabasesStreamingApi.md#streamDomainerCctld) | **GET** /v3.3/stream/domainer/cctld | Stream newly registered ccTLD domains (CSV) |
| [**streamDomainerCctldCleaned**](DatabasesStreamingApi.md#streamDomainerCctldCleaned) | **GET** /v3.3/stream/domainer/cctld/cleaned | Stream cleaned newly registered ccTLD domains (CSV) |
| [**streamDomainerCctldCleanedEmail**](DatabasesStreamingApi.md#streamDomainerCctldCleanedEmail) | **GET** /v3.3/stream/domainer/cctld/cleaned/email | Stream cleaned newly registered ccTLD domains with an email (CSV) |
| [**streamDomainerCctldCleanedPhone**](DatabasesStreamingApi.md#streamDomainerCctldCleanedPhone) | **GET** /v3.3/stream/domainer/cctld/cleaned/phone | Stream cleaned newly registered ccTLD domains with a phone (CSV) |
| [**streamDomainerCctldCleanedSample**](DatabasesStreamingApi.md#streamDomainerCctldCleanedSample) | **GET** /v3.3/stream/domainer/sample/cctld/cleaned | Stream a sample of cleaned newly registered ccTLD domains (CSV) |
| [**streamDomainerCctldSample**](DatabasesStreamingApi.md#streamDomainerCctldSample) | **GET** /v3.3/stream/domainer/sample/cctld | Stream a sample of newly registered ccTLD domains (CSV) |
| [**streamDomainerDropped**](DatabasesStreamingApi.md#streamDomainerDropped) | **GET** /v3.3/stream/domainer/dropped | Stream dropped domains (CSV) |
| [**streamDomainerDroppedBacklinks**](DatabasesStreamingApi.md#streamDomainerDroppedBacklinks) | **GET** /v3.3/stream/domainer/dropped/backlinks | Stream dropped domains with backlinks (CSV) |
| [**streamDomainerDroppedBacklinksSample**](DatabasesStreamingApi.md#streamDomainerDroppedBacklinksSample) | **GET** /v3.3/stream/domainer/sample/dropped/backlinks | Stream a sample of dropped domains with backlinks (CSV) |
| [**streamDomainerDroppedSample**](DatabasesStreamingApi.md#streamDomainerDroppedSample) | **GET** /v3.3/stream/domainer/sample/dropped | Stream a sample of dropped domains (CSV) |
| [**streamDomainerExpired**](DatabasesStreamingApi.md#streamDomainerExpired) | **GET** /v3.3/stream/domainer/expired | Stream expiring domains (CSV) |
| [**streamDomainerExpiredCleaned**](DatabasesStreamingApi.md#streamDomainerExpiredCleaned) | **GET** /v3.3/stream/domainer/expired/cleaned | Stream cleaned expiring domains (CSV) |
| [**streamDomainerExpiredCleanedEmail**](DatabasesStreamingApi.md#streamDomainerExpiredCleanedEmail) | **GET** /v3.3/stream/domainer/expired/cleaned/email | Stream cleaned expiring domains with an email (CSV) |
| [**streamDomainerExpiredCleanedPhone**](DatabasesStreamingApi.md#streamDomainerExpiredCleanedPhone) | **GET** /v3.3/stream/domainer/expired/cleaned/phone | Stream cleaned expiring domains with a phone (CSV) |
| [**streamDomainerExpiredCleanedSample**](DatabasesStreamingApi.md#streamDomainerExpiredCleanedSample) | **GET** /v3.3/stream/domainer/sample/expired/cleaned | Stream a sample of cleaned expiring domains (CSV) |
| [**streamDomainerExpiredSample**](DatabasesStreamingApi.md#streamDomainerExpiredSample) | **GET** /v3.3/stream/domainer/sample/expired | Stream a sample of expiring domains (CSV) |
| [**streamDomainerGtld**](DatabasesStreamingApi.md#streamDomainerGtld) | **GET** /v3.3/stream/domainer/gtld | Stream newly registered gTLD domains (CSV) |
| [**streamDomainerGtldCleaned**](DatabasesStreamingApi.md#streamDomainerGtldCleaned) | **GET** /v3.3/stream/domainer/gtld/cleaned | Stream cleaned newly registered gTLD domains (CSV) |
| [**streamDomainerGtldCleanedEmail**](DatabasesStreamingApi.md#streamDomainerGtldCleanedEmail) | **GET** /v3.3/stream/domainer/gtld/cleaned/email | Stream cleaned newly registered gTLD domains with an email (CSV) |
| [**streamDomainerGtldCleanedPhone**](DatabasesStreamingApi.md#streamDomainerGtldCleanedPhone) | **GET** /v3.3/stream/domainer/gtld/cleaned/phone | Stream cleaned newly registered gTLD domains with a phone (CSV) |
| [**streamDomainerGtldCleanedSample**](DatabasesStreamingApi.md#streamDomainerGtldCleanedSample) | **GET** /v3.3/stream/domainer/sample/gtld/cleaned | Stream a sample of cleaned newly registered gTLD domains (CSV) |
| [**streamDomainerGtldSample**](DatabasesStreamingApi.md#streamDomainerGtldSample) | **GET** /v3.3/stream/domainer/sample/gtld | Stream a sample of newly registered gTLD domains (CSV) |
| [**streamThreatFeedMalware**](DatabasesStreamingApi.md#streamThreatFeedMalware) | **GET** /v3.4/stream/threat-feed/malware | Stream the daily malware threat feed (CSV) |
| [**streamThreatFeedMalwareSample**](DatabasesStreamingApi.md#streamThreatFeedMalwareSample) | **GET** /v3.4/stream/threat-feed/malware/sample | Stream a sample of the malware threat feed (CSV) |
| [**streamThreatFeedPhishing**](DatabasesStreamingApi.md#streamThreatFeedPhishing) | **GET** /v3.4/stream/threat-feed/phishing | Stream the daily phishing threat feed (CSV) |
| [**streamThreatFeedPhishingSample**](DatabasesStreamingApi.md#streamThreatFeedPhishingSample) | **GET** /v3.4/stream/threat-feed/phishing/sample | Stream a sample of the phishing threat feed (CSV) |
| [**streamThreatFeedSpam**](DatabasesStreamingApi.md#streamThreatFeedSpam) | **GET** /v3.4/stream/threat-feed/spam | Stream the daily spam threat feed (CSV) |
| [**streamThreatFeedSpamSample**](DatabasesStreamingApi.md#streamThreatFeedSpamSample) | **GET** /v3.4/stream/threat-feed/spam/sample | Stream a sample of the spam threat feed (CSV) |


<a id="streamDomainerCctld"></a>
# **streamDomainerCctld**
> String streamDomainerCctld(date, whois, offset, limit)

Stream newly registered ccTLD domains (CSV)

Streams the daily file of newly registered ccTLD domains for a given date. Pass whois&#x3D;true for the full WHOIS record with a CSV header, or whois&#x3D;false for domain names only. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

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
import com.whoisfreaks.client.api.DatabasesStreamingApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://api.whoisfreaks.com");
    
    // Configure API key authorization: ApiKeyAuth
    ApiKeyAuth ApiKeyAuth = (ApiKeyAuth) defaultClient.getAuthentication("ApiKeyAuth");
    ApiKeyAuth.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //ApiKeyAuth.setApiKeyPrefix("Token");

    DatabasesStreamingApi apiInstance = new DatabasesStreamingApi(defaultClient);
    LocalDate date = LocalDate.parse("2026-10-01"); // LocalDate | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints.
    Boolean whois = false; // Boolean | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those.
    Long offset = 0L; // Long | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one.
    Long limit = 100L; // Long | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own.
    try {
      String result = apiInstance.streamDomainerCctld(date, whois, offset, limit);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling DatabasesStreamingApi#streamDomainerCctld");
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
| **date** | **LocalDate**| yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints. | |
| **whois** | **Boolean**| true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [optional] [default to false] |
| **offset** | **Long**| Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] |
| **limit** | **Long**| Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] |

### Return type

**String**

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Plain CSV text, streamed as the file is read |  -  |
| **4XX** | Error response (4XX) |  -  |

<a id="streamDomainerCctldCleaned"></a>
# **streamDomainerCctldCleaned**
> String streamDomainerCctldCleaned(date, whois, offset, limit)

Stream cleaned newly registered ccTLD domains (CSV)

Streams the daily file of cleaned newly registered ccTLD domains for a given date. Pass whois&#x3D;true for the full WHOIS record with a CSV header, or whois&#x3D;false for domain names only. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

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
import com.whoisfreaks.client.api.DatabasesStreamingApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://api.whoisfreaks.com");
    
    // Configure API key authorization: ApiKeyAuth
    ApiKeyAuth ApiKeyAuth = (ApiKeyAuth) defaultClient.getAuthentication("ApiKeyAuth");
    ApiKeyAuth.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //ApiKeyAuth.setApiKeyPrefix("Token");

    DatabasesStreamingApi apiInstance = new DatabasesStreamingApi(defaultClient);
    LocalDate date = LocalDate.parse("2026-10-01"); // LocalDate | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints.
    Boolean whois = false; // Boolean | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those.
    Long offset = 0L; // Long | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one.
    Long limit = 100L; // Long | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own.
    try {
      String result = apiInstance.streamDomainerCctldCleaned(date, whois, offset, limit);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling DatabasesStreamingApi#streamDomainerCctldCleaned");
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
| **date** | **LocalDate**| yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints. | |
| **whois** | **Boolean**| true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [optional] [default to false] |
| **offset** | **Long**| Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] |
| **limit** | **Long**| Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] |

### Return type

**String**

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Plain CSV text, streamed as the file is read |  -  |
| **4XX** | Error response (4XX) |  -  |

<a id="streamDomainerCctldCleanedEmail"></a>
# **streamDomainerCctldCleanedEmail**
> String streamDomainerCctldCleanedEmail(date, whois, offset, limit)

Stream cleaned newly registered ccTLD domains with an email (CSV)

Streams the daily file of cleaned newly registered ccTLD domains with an email for a given date. Pass whois&#x3D;true for the full WHOIS record with a CSV header, or whois&#x3D;false for domain names only. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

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
import com.whoisfreaks.client.api.DatabasesStreamingApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://api.whoisfreaks.com");
    
    // Configure API key authorization: ApiKeyAuth
    ApiKeyAuth ApiKeyAuth = (ApiKeyAuth) defaultClient.getAuthentication("ApiKeyAuth");
    ApiKeyAuth.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //ApiKeyAuth.setApiKeyPrefix("Token");

    DatabasesStreamingApi apiInstance = new DatabasesStreamingApi(defaultClient);
    LocalDate date = LocalDate.parse("2026-10-01"); // LocalDate | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints.
    Boolean whois = false; // Boolean | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those.
    Long offset = 0L; // Long | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one.
    Long limit = 100L; // Long | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own.
    try {
      String result = apiInstance.streamDomainerCctldCleanedEmail(date, whois, offset, limit);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling DatabasesStreamingApi#streamDomainerCctldCleanedEmail");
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
| **date** | **LocalDate**| yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints. | |
| **whois** | **Boolean**| true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [optional] [default to false] |
| **offset** | **Long**| Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] |
| **limit** | **Long**| Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] |

### Return type

**String**

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Plain CSV text, streamed as the file is read |  -  |
| **4XX** | Error response (4XX) |  -  |

<a id="streamDomainerCctldCleanedPhone"></a>
# **streamDomainerCctldCleanedPhone**
> String streamDomainerCctldCleanedPhone(date, whois, offset, limit)

Stream cleaned newly registered ccTLD domains with a phone (CSV)

Streams the daily file of cleaned newly registered ccTLD domains with a phone for a given date. Pass whois&#x3D;true for the full WHOIS record with a CSV header, or whois&#x3D;false for domain names only. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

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
import com.whoisfreaks.client.api.DatabasesStreamingApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://api.whoisfreaks.com");
    
    // Configure API key authorization: ApiKeyAuth
    ApiKeyAuth ApiKeyAuth = (ApiKeyAuth) defaultClient.getAuthentication("ApiKeyAuth");
    ApiKeyAuth.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //ApiKeyAuth.setApiKeyPrefix("Token");

    DatabasesStreamingApi apiInstance = new DatabasesStreamingApi(defaultClient);
    LocalDate date = LocalDate.parse("2026-10-01"); // LocalDate | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints.
    Boolean whois = false; // Boolean | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those.
    Long offset = 0L; // Long | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one.
    Long limit = 100L; // Long | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own.
    try {
      String result = apiInstance.streamDomainerCctldCleanedPhone(date, whois, offset, limit);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling DatabasesStreamingApi#streamDomainerCctldCleanedPhone");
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
| **date** | **LocalDate**| yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints. | |
| **whois** | **Boolean**| true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [optional] [default to false] |
| **offset** | **Long**| Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] |
| **limit** | **Long**| Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] |

### Return type

**String**

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Plain CSV text, streamed as the file is read |  -  |
| **4XX** | Error response (4XX) |  -  |

<a id="streamDomainerCctldCleanedSample"></a>
# **streamDomainerCctldCleanedSample**
> String streamDomainerCctldCleanedSample(whois, offset, limit)

Stream a sample of cleaned newly registered ccTLD domains (CSV)

Streams a fixed sample of cleaned newly registered ccTLD domains. No API key and no date are needed, so it is the quickest way to check the schema. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

### Example
```java
// Import classes:
import com.whoisfreaks.client.ApiClient;
import com.whoisfreaks.client.ApiException;
import com.whoisfreaks.client.Configuration;
import com.whoisfreaks.client.model.*;
import java.io.File;
import java.time.LocalDate;
import java.util.List;
import com.whoisfreaks.client.api.DatabasesStreamingApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://api.whoisfreaks.com");

    DatabasesStreamingApi apiInstance = new DatabasesStreamingApi(defaultClient);
    Boolean whois = false; // Boolean | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those.
    Long offset = 0L; // Long | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one.
    Long limit = 100L; // Long | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own.
    try {
      String result = apiInstance.streamDomainerCctldCleanedSample(whois, offset, limit);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling DatabasesStreamingApi#streamDomainerCctldCleanedSample");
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
| **whois** | **Boolean**| true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [optional] [default to false] |
| **offset** | **Long**| Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] |
| **limit** | **Long**| Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] |

### Return type

**String**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Plain CSV text, streamed as the file is read |  -  |
| **4XX** | Error response (4XX) |  -  |

<a id="streamDomainerCctldSample"></a>
# **streamDomainerCctldSample**
> String streamDomainerCctldSample(whois, offset, limit)

Stream a sample of newly registered ccTLD domains (CSV)

Streams a fixed sample of newly registered ccTLD domains. No API key and no date are needed, so it is the quickest way to check the schema. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

### Example
```java
// Import classes:
import com.whoisfreaks.client.ApiClient;
import com.whoisfreaks.client.ApiException;
import com.whoisfreaks.client.Configuration;
import com.whoisfreaks.client.model.*;
import java.io.File;
import java.time.LocalDate;
import java.util.List;
import com.whoisfreaks.client.api.DatabasesStreamingApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://api.whoisfreaks.com");

    DatabasesStreamingApi apiInstance = new DatabasesStreamingApi(defaultClient);
    Boolean whois = false; // Boolean | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those.
    Long offset = 0L; // Long | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one.
    Long limit = 100L; // Long | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own.
    try {
      String result = apiInstance.streamDomainerCctldSample(whois, offset, limit);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling DatabasesStreamingApi#streamDomainerCctldSample");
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
| **whois** | **Boolean**| true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [optional] [default to false] |
| **offset** | **Long**| Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] |
| **limit** | **Long**| Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] |

### Return type

**String**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Plain CSV text, streamed as the file is read |  -  |
| **4XX** | Error response (4XX) |  -  |

<a id="streamDomainerDropped"></a>
# **streamDomainerDropped**
> String streamDomainerDropped(date, whois, offset, limit)

Stream dropped domains (CSV)

Streams the daily file of dropped domains for a given date. Pass whois&#x3D;true for the full WHOIS record with a CSV header, or whois&#x3D;false for domain names only. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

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
import com.whoisfreaks.client.api.DatabasesStreamingApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://api.whoisfreaks.com");
    
    // Configure API key authorization: ApiKeyAuth
    ApiKeyAuth ApiKeyAuth = (ApiKeyAuth) defaultClient.getAuthentication("ApiKeyAuth");
    ApiKeyAuth.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //ApiKeyAuth.setApiKeyPrefix("Token");

    DatabasesStreamingApi apiInstance = new DatabasesStreamingApi(defaultClient);
    LocalDate date = LocalDate.parse("2026-10-01"); // LocalDate | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints.
    Boolean whois = false; // Boolean | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those.
    Long offset = 0L; // Long | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one.
    Long limit = 100L; // Long | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own.
    try {
      String result = apiInstance.streamDomainerDropped(date, whois, offset, limit);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling DatabasesStreamingApi#streamDomainerDropped");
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
| **date** | **LocalDate**| yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints. | |
| **whois** | **Boolean**| true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [optional] [default to false] |
| **offset** | **Long**| Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] |
| **limit** | **Long**| Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] |

### Return type

**String**

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Plain CSV text, streamed as the file is read |  -  |
| **4XX** | Error response (4XX) |  -  |

<a id="streamDomainerDroppedBacklinks"></a>
# **streamDomainerDroppedBacklinks**
> String streamDomainerDroppedBacklinks(date, whois, offset, limit)

Stream dropped domains with backlinks (CSV)

Streams the daily file of dropped domains with backlinks for a given date. Pass whois&#x3D;true for the full WHOIS record with a CSV header, or whois&#x3D;false for domain names only. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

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
import com.whoisfreaks.client.api.DatabasesStreamingApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://api.whoisfreaks.com");
    
    // Configure API key authorization: ApiKeyAuth
    ApiKeyAuth ApiKeyAuth = (ApiKeyAuth) defaultClient.getAuthentication("ApiKeyAuth");
    ApiKeyAuth.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //ApiKeyAuth.setApiKeyPrefix("Token");

    DatabasesStreamingApi apiInstance = new DatabasesStreamingApi(defaultClient);
    LocalDate date = LocalDate.parse("2026-10-01"); // LocalDate | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints.
    Boolean whois = false; // Boolean | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those.
    Long offset = 0L; // Long | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one.
    Long limit = 100L; // Long | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own.
    try {
      String result = apiInstance.streamDomainerDroppedBacklinks(date, whois, offset, limit);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling DatabasesStreamingApi#streamDomainerDroppedBacklinks");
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
| **date** | **LocalDate**| yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints. | |
| **whois** | **Boolean**| true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [optional] [default to false] |
| **offset** | **Long**| Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] |
| **limit** | **Long**| Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] |

### Return type

**String**

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Plain CSV text, streamed as the file is read |  -  |
| **4XX** | Error response (4XX) |  -  |

<a id="streamDomainerDroppedBacklinksSample"></a>
# **streamDomainerDroppedBacklinksSample**
> String streamDomainerDroppedBacklinksSample(whois, offset, limit)

Stream a sample of dropped domains with backlinks (CSV)

Streams a fixed sample of dropped domains with backlinks. No API key and no date are needed, so it is the quickest way to check the schema. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

### Example
```java
// Import classes:
import com.whoisfreaks.client.ApiClient;
import com.whoisfreaks.client.ApiException;
import com.whoisfreaks.client.Configuration;
import com.whoisfreaks.client.model.*;
import java.io.File;
import java.time.LocalDate;
import java.util.List;
import com.whoisfreaks.client.api.DatabasesStreamingApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://api.whoisfreaks.com");

    DatabasesStreamingApi apiInstance = new DatabasesStreamingApi(defaultClient);
    Boolean whois = false; // Boolean | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those.
    Long offset = 0L; // Long | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one.
    Long limit = 100L; // Long | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own.
    try {
      String result = apiInstance.streamDomainerDroppedBacklinksSample(whois, offset, limit);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling DatabasesStreamingApi#streamDomainerDroppedBacklinksSample");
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
| **whois** | **Boolean**| true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [optional] [default to false] |
| **offset** | **Long**| Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] |
| **limit** | **Long**| Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] |

### Return type

**String**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Plain CSV text, streamed as the file is read |  -  |
| **4XX** | Error response (4XX) |  -  |

<a id="streamDomainerDroppedSample"></a>
# **streamDomainerDroppedSample**
> String streamDomainerDroppedSample(whois, offset, limit)

Stream a sample of dropped domains (CSV)

Streams a fixed sample of dropped domains. No API key and no date are needed, so it is the quickest way to check the schema. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

### Example
```java
// Import classes:
import com.whoisfreaks.client.ApiClient;
import com.whoisfreaks.client.ApiException;
import com.whoisfreaks.client.Configuration;
import com.whoisfreaks.client.model.*;
import java.io.File;
import java.time.LocalDate;
import java.util.List;
import com.whoisfreaks.client.api.DatabasesStreamingApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://api.whoisfreaks.com");

    DatabasesStreamingApi apiInstance = new DatabasesStreamingApi(defaultClient);
    Boolean whois = false; // Boolean | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those.
    Long offset = 0L; // Long | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one.
    Long limit = 100L; // Long | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own.
    try {
      String result = apiInstance.streamDomainerDroppedSample(whois, offset, limit);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling DatabasesStreamingApi#streamDomainerDroppedSample");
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
| **whois** | **Boolean**| true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [optional] [default to false] |
| **offset** | **Long**| Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] |
| **limit** | **Long**| Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] |

### Return type

**String**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Plain CSV text, streamed as the file is read |  -  |
| **4XX** | Error response (4XX) |  -  |

<a id="streamDomainerExpired"></a>
# **streamDomainerExpired**
> String streamDomainerExpired(date, whois, offset, limit)

Stream expiring domains (CSV)

Streams the daily file of expiring domains for a given date. Pass whois&#x3D;true for the full WHOIS record with a CSV header, or whois&#x3D;false for domain names only. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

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
import com.whoisfreaks.client.api.DatabasesStreamingApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://api.whoisfreaks.com");
    
    // Configure API key authorization: ApiKeyAuth
    ApiKeyAuth ApiKeyAuth = (ApiKeyAuth) defaultClient.getAuthentication("ApiKeyAuth");
    ApiKeyAuth.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //ApiKeyAuth.setApiKeyPrefix("Token");

    DatabasesStreamingApi apiInstance = new DatabasesStreamingApi(defaultClient);
    LocalDate date = LocalDate.parse("2026-10-01"); // LocalDate | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints.
    Boolean whois = false; // Boolean | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those.
    Long offset = 0L; // Long | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one.
    Long limit = 100L; // Long | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own.
    try {
      String result = apiInstance.streamDomainerExpired(date, whois, offset, limit);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling DatabasesStreamingApi#streamDomainerExpired");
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
| **date** | **LocalDate**| yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints. | |
| **whois** | **Boolean**| true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [optional] [default to false] |
| **offset** | **Long**| Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] |
| **limit** | **Long**| Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] |

### Return type

**String**

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Plain CSV text, streamed as the file is read |  -  |
| **4XX** | Error response (4XX) |  -  |

<a id="streamDomainerExpiredCleaned"></a>
# **streamDomainerExpiredCleaned**
> String streamDomainerExpiredCleaned(date, whois, offset, limit)

Stream cleaned expiring domains (CSV)

Streams the daily file of cleaned expiring domains for a given date. Pass whois&#x3D;true for the full WHOIS record with a CSV header, or whois&#x3D;false for domain names only. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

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
import com.whoisfreaks.client.api.DatabasesStreamingApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://api.whoisfreaks.com");
    
    // Configure API key authorization: ApiKeyAuth
    ApiKeyAuth ApiKeyAuth = (ApiKeyAuth) defaultClient.getAuthentication("ApiKeyAuth");
    ApiKeyAuth.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //ApiKeyAuth.setApiKeyPrefix("Token");

    DatabasesStreamingApi apiInstance = new DatabasesStreamingApi(defaultClient);
    LocalDate date = LocalDate.parse("2026-10-01"); // LocalDate | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints.
    Boolean whois = false; // Boolean | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those.
    Long offset = 0L; // Long | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one.
    Long limit = 100L; // Long | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own.
    try {
      String result = apiInstance.streamDomainerExpiredCleaned(date, whois, offset, limit);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling DatabasesStreamingApi#streamDomainerExpiredCleaned");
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
| **date** | **LocalDate**| yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints. | |
| **whois** | **Boolean**| true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [optional] [default to false] |
| **offset** | **Long**| Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] |
| **limit** | **Long**| Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] |

### Return type

**String**

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Plain CSV text, streamed as the file is read |  -  |
| **4XX** | Error response (4XX) |  -  |

<a id="streamDomainerExpiredCleanedEmail"></a>
# **streamDomainerExpiredCleanedEmail**
> String streamDomainerExpiredCleanedEmail(date, whois, offset, limit)

Stream cleaned expiring domains with an email (CSV)

Streams the daily file of cleaned expiring domains with an email for a given date. Pass whois&#x3D;true for the full WHOIS record with a CSV header, or whois&#x3D;false for domain names only. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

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
import com.whoisfreaks.client.api.DatabasesStreamingApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://api.whoisfreaks.com");
    
    // Configure API key authorization: ApiKeyAuth
    ApiKeyAuth ApiKeyAuth = (ApiKeyAuth) defaultClient.getAuthentication("ApiKeyAuth");
    ApiKeyAuth.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //ApiKeyAuth.setApiKeyPrefix("Token");

    DatabasesStreamingApi apiInstance = new DatabasesStreamingApi(defaultClient);
    LocalDate date = LocalDate.parse("2026-10-01"); // LocalDate | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints.
    Boolean whois = false; // Boolean | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those.
    Long offset = 0L; // Long | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one.
    Long limit = 100L; // Long | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own.
    try {
      String result = apiInstance.streamDomainerExpiredCleanedEmail(date, whois, offset, limit);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling DatabasesStreamingApi#streamDomainerExpiredCleanedEmail");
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
| **date** | **LocalDate**| yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints. | |
| **whois** | **Boolean**| true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [optional] [default to false] |
| **offset** | **Long**| Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] |
| **limit** | **Long**| Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] |

### Return type

**String**

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Plain CSV text, streamed as the file is read |  -  |
| **4XX** | Error response (4XX) |  -  |

<a id="streamDomainerExpiredCleanedPhone"></a>
# **streamDomainerExpiredCleanedPhone**
> String streamDomainerExpiredCleanedPhone(date, whois, offset, limit)

Stream cleaned expiring domains with a phone (CSV)

Streams the daily file of cleaned expiring domains with a phone for a given date. Pass whois&#x3D;true for the full WHOIS record with a CSV header, or whois&#x3D;false for domain names only. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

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
import com.whoisfreaks.client.api.DatabasesStreamingApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://api.whoisfreaks.com");
    
    // Configure API key authorization: ApiKeyAuth
    ApiKeyAuth ApiKeyAuth = (ApiKeyAuth) defaultClient.getAuthentication("ApiKeyAuth");
    ApiKeyAuth.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //ApiKeyAuth.setApiKeyPrefix("Token");

    DatabasesStreamingApi apiInstance = new DatabasesStreamingApi(defaultClient);
    LocalDate date = LocalDate.parse("2026-10-01"); // LocalDate | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints.
    Boolean whois = false; // Boolean | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those.
    Long offset = 0L; // Long | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one.
    Long limit = 100L; // Long | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own.
    try {
      String result = apiInstance.streamDomainerExpiredCleanedPhone(date, whois, offset, limit);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling DatabasesStreamingApi#streamDomainerExpiredCleanedPhone");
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
| **date** | **LocalDate**| yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints. | |
| **whois** | **Boolean**| true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [optional] [default to false] |
| **offset** | **Long**| Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] |
| **limit** | **Long**| Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] |

### Return type

**String**

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Plain CSV text, streamed as the file is read |  -  |
| **4XX** | Error response (4XX) |  -  |

<a id="streamDomainerExpiredCleanedSample"></a>
# **streamDomainerExpiredCleanedSample**
> String streamDomainerExpiredCleanedSample(whois, offset, limit)

Stream a sample of cleaned expiring domains (CSV)

Streams a fixed sample of cleaned expiring domains. No API key and no date are needed, so it is the quickest way to check the schema. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

### Example
```java
// Import classes:
import com.whoisfreaks.client.ApiClient;
import com.whoisfreaks.client.ApiException;
import com.whoisfreaks.client.Configuration;
import com.whoisfreaks.client.model.*;
import java.io.File;
import java.time.LocalDate;
import java.util.List;
import com.whoisfreaks.client.api.DatabasesStreamingApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://api.whoisfreaks.com");

    DatabasesStreamingApi apiInstance = new DatabasesStreamingApi(defaultClient);
    Boolean whois = false; // Boolean | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those.
    Long offset = 0L; // Long | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one.
    Long limit = 100L; // Long | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own.
    try {
      String result = apiInstance.streamDomainerExpiredCleanedSample(whois, offset, limit);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling DatabasesStreamingApi#streamDomainerExpiredCleanedSample");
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
| **whois** | **Boolean**| true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [optional] [default to false] |
| **offset** | **Long**| Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] |
| **limit** | **Long**| Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] |

### Return type

**String**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Plain CSV text, streamed as the file is read |  -  |
| **4XX** | Error response (4XX) |  -  |

<a id="streamDomainerExpiredSample"></a>
# **streamDomainerExpiredSample**
> String streamDomainerExpiredSample(whois, offset, limit)

Stream a sample of expiring domains (CSV)

Streams a fixed sample of expiring domains. No API key and no date are needed, so it is the quickest way to check the schema. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

### Example
```java
// Import classes:
import com.whoisfreaks.client.ApiClient;
import com.whoisfreaks.client.ApiException;
import com.whoisfreaks.client.Configuration;
import com.whoisfreaks.client.model.*;
import java.io.File;
import java.time.LocalDate;
import java.util.List;
import com.whoisfreaks.client.api.DatabasesStreamingApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://api.whoisfreaks.com");

    DatabasesStreamingApi apiInstance = new DatabasesStreamingApi(defaultClient);
    Boolean whois = false; // Boolean | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those.
    Long offset = 0L; // Long | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one.
    Long limit = 100L; // Long | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own.
    try {
      String result = apiInstance.streamDomainerExpiredSample(whois, offset, limit);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling DatabasesStreamingApi#streamDomainerExpiredSample");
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
| **whois** | **Boolean**| true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [optional] [default to false] |
| **offset** | **Long**| Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] |
| **limit** | **Long**| Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] |

### Return type

**String**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Plain CSV text, streamed as the file is read |  -  |
| **4XX** | Error response (4XX) |  -  |

<a id="streamDomainerGtld"></a>
# **streamDomainerGtld**
> String streamDomainerGtld(date, whois, offset, limit)

Stream newly registered gTLD domains (CSV)

Streams the daily file of newly registered gTLD domains for a given date. Pass whois&#x3D;true for the full WHOIS record with a CSV header, or whois&#x3D;false for domain names only. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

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
import com.whoisfreaks.client.api.DatabasesStreamingApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://api.whoisfreaks.com");
    
    // Configure API key authorization: ApiKeyAuth
    ApiKeyAuth ApiKeyAuth = (ApiKeyAuth) defaultClient.getAuthentication("ApiKeyAuth");
    ApiKeyAuth.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //ApiKeyAuth.setApiKeyPrefix("Token");

    DatabasesStreamingApi apiInstance = new DatabasesStreamingApi(defaultClient);
    LocalDate date = LocalDate.parse("2026-10-01"); // LocalDate | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints.
    Boolean whois = false; // Boolean | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those.
    Long offset = 0L; // Long | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one.
    Long limit = 100L; // Long | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own.
    try {
      String result = apiInstance.streamDomainerGtld(date, whois, offset, limit);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling DatabasesStreamingApi#streamDomainerGtld");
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
| **date** | **LocalDate**| yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints. | |
| **whois** | **Boolean**| true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [optional] [default to false] |
| **offset** | **Long**| Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] |
| **limit** | **Long**| Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] |

### Return type

**String**

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Plain CSV text, streamed as the file is read |  -  |
| **4XX** | Error response (4XX) |  -  |

<a id="streamDomainerGtldCleaned"></a>
# **streamDomainerGtldCleaned**
> String streamDomainerGtldCleaned(date, whois, offset, limit)

Stream cleaned newly registered gTLD domains (CSV)

Streams the daily file of cleaned newly registered gTLD domains for a given date. Pass whois&#x3D;true for the full WHOIS record with a CSV header, or whois&#x3D;false for domain names only. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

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
import com.whoisfreaks.client.api.DatabasesStreamingApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://api.whoisfreaks.com");
    
    // Configure API key authorization: ApiKeyAuth
    ApiKeyAuth ApiKeyAuth = (ApiKeyAuth) defaultClient.getAuthentication("ApiKeyAuth");
    ApiKeyAuth.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //ApiKeyAuth.setApiKeyPrefix("Token");

    DatabasesStreamingApi apiInstance = new DatabasesStreamingApi(defaultClient);
    LocalDate date = LocalDate.parse("2026-10-01"); // LocalDate | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints.
    Boolean whois = false; // Boolean | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those.
    Long offset = 0L; // Long | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one.
    Long limit = 100L; // Long | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own.
    try {
      String result = apiInstance.streamDomainerGtldCleaned(date, whois, offset, limit);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling DatabasesStreamingApi#streamDomainerGtldCleaned");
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
| **date** | **LocalDate**| yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints. | |
| **whois** | **Boolean**| true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [optional] [default to false] |
| **offset** | **Long**| Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] |
| **limit** | **Long**| Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] |

### Return type

**String**

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Plain CSV text, streamed as the file is read |  -  |
| **4XX** | Error response (4XX) |  -  |

<a id="streamDomainerGtldCleanedEmail"></a>
# **streamDomainerGtldCleanedEmail**
> String streamDomainerGtldCleanedEmail(date, whois, offset, limit)

Stream cleaned newly registered gTLD domains with an email (CSV)

Streams the daily file of cleaned newly registered gTLD domains with an email for a given date. Pass whois&#x3D;true for the full WHOIS record with a CSV header, or whois&#x3D;false for domain names only. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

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
import com.whoisfreaks.client.api.DatabasesStreamingApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://api.whoisfreaks.com");
    
    // Configure API key authorization: ApiKeyAuth
    ApiKeyAuth ApiKeyAuth = (ApiKeyAuth) defaultClient.getAuthentication("ApiKeyAuth");
    ApiKeyAuth.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //ApiKeyAuth.setApiKeyPrefix("Token");

    DatabasesStreamingApi apiInstance = new DatabasesStreamingApi(defaultClient);
    LocalDate date = LocalDate.parse("2026-10-01"); // LocalDate | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints.
    Boolean whois = false; // Boolean | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those.
    Long offset = 0L; // Long | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one.
    Long limit = 100L; // Long | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own.
    try {
      String result = apiInstance.streamDomainerGtldCleanedEmail(date, whois, offset, limit);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling DatabasesStreamingApi#streamDomainerGtldCleanedEmail");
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
| **date** | **LocalDate**| yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints. | |
| **whois** | **Boolean**| true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [optional] [default to false] |
| **offset** | **Long**| Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] |
| **limit** | **Long**| Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] |

### Return type

**String**

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Plain CSV text, streamed as the file is read |  -  |
| **4XX** | Error response (4XX) |  -  |

<a id="streamDomainerGtldCleanedPhone"></a>
# **streamDomainerGtldCleanedPhone**
> String streamDomainerGtldCleanedPhone(date, whois, offset, limit)

Stream cleaned newly registered gTLD domains with a phone (CSV)

Streams the daily file of cleaned newly registered gTLD domains with a phone for a given date. Pass whois&#x3D;true for the full WHOIS record with a CSV header, or whois&#x3D;false for domain names only. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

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
import com.whoisfreaks.client.api.DatabasesStreamingApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://api.whoisfreaks.com");
    
    // Configure API key authorization: ApiKeyAuth
    ApiKeyAuth ApiKeyAuth = (ApiKeyAuth) defaultClient.getAuthentication("ApiKeyAuth");
    ApiKeyAuth.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //ApiKeyAuth.setApiKeyPrefix("Token");

    DatabasesStreamingApi apiInstance = new DatabasesStreamingApi(defaultClient);
    LocalDate date = LocalDate.parse("2026-10-01"); // LocalDate | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints.
    Boolean whois = false; // Boolean | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those.
    Long offset = 0L; // Long | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one.
    Long limit = 100L; // Long | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own.
    try {
      String result = apiInstance.streamDomainerGtldCleanedPhone(date, whois, offset, limit);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling DatabasesStreamingApi#streamDomainerGtldCleanedPhone");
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
| **date** | **LocalDate**| yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints. | |
| **whois** | **Boolean**| true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [optional] [default to false] |
| **offset** | **Long**| Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] |
| **limit** | **Long**| Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] |

### Return type

**String**

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Plain CSV text, streamed as the file is read |  -  |
| **4XX** | Error response (4XX) |  -  |

<a id="streamDomainerGtldCleanedSample"></a>
# **streamDomainerGtldCleanedSample**
> String streamDomainerGtldCleanedSample(whois, offset, limit)

Stream a sample of cleaned newly registered gTLD domains (CSV)

Streams a fixed sample of cleaned newly registered gTLD domains. No API key and no date are needed, so it is the quickest way to check the schema. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

### Example
```java
// Import classes:
import com.whoisfreaks.client.ApiClient;
import com.whoisfreaks.client.ApiException;
import com.whoisfreaks.client.Configuration;
import com.whoisfreaks.client.model.*;
import java.io.File;
import java.time.LocalDate;
import java.util.List;
import com.whoisfreaks.client.api.DatabasesStreamingApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://api.whoisfreaks.com");

    DatabasesStreamingApi apiInstance = new DatabasesStreamingApi(defaultClient);
    Boolean whois = false; // Boolean | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those.
    Long offset = 0L; // Long | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one.
    Long limit = 100L; // Long | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own.
    try {
      String result = apiInstance.streamDomainerGtldCleanedSample(whois, offset, limit);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling DatabasesStreamingApi#streamDomainerGtldCleanedSample");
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
| **whois** | **Boolean**| true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [optional] [default to false] |
| **offset** | **Long**| Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] |
| **limit** | **Long**| Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] |

### Return type

**String**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Plain CSV text, streamed as the file is read |  -  |
| **4XX** | Error response (4XX) |  -  |

<a id="streamDomainerGtldSample"></a>
# **streamDomainerGtldSample**
> String streamDomainerGtldSample(whois, offset, limit)

Stream a sample of newly registered gTLD domains (CSV)

Streams a fixed sample of newly registered gTLD domains. No API key and no date are needed, so it is the quickest way to check the schema. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

### Example
```java
// Import classes:
import com.whoisfreaks.client.ApiClient;
import com.whoisfreaks.client.ApiException;
import com.whoisfreaks.client.Configuration;
import com.whoisfreaks.client.model.*;
import java.io.File;
import java.time.LocalDate;
import java.util.List;
import com.whoisfreaks.client.api.DatabasesStreamingApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://api.whoisfreaks.com");

    DatabasesStreamingApi apiInstance = new DatabasesStreamingApi(defaultClient);
    Boolean whois = false; // Boolean | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those.
    Long offset = 0L; // Long | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one.
    Long limit = 100L; // Long | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own.
    try {
      String result = apiInstance.streamDomainerGtldSample(whois, offset, limit);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling DatabasesStreamingApi#streamDomainerGtldSample");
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
| **whois** | **Boolean**| true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [optional] [default to false] |
| **offset** | **Long**| Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] |
| **limit** | **Long**| Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] |

### Return type

**String**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Plain CSV text, streamed as the file is read |  -  |
| **4XX** | Error response (4XX) |  -  |

<a id="streamThreatFeedMalware"></a>
# **streamThreatFeedMalware**
> String streamThreatFeedMalware(date, offset, limit)

Stream the daily malware threat feed (CSV)

Streams the daily malware threat feed for a given date. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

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
import com.whoisfreaks.client.api.DatabasesStreamingApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://api.whoisfreaks.com");
    
    // Configure API key authorization: ApiKeyAuth
    ApiKeyAuth ApiKeyAuth = (ApiKeyAuth) defaultClient.getAuthentication("ApiKeyAuth");
    ApiKeyAuth.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //ApiKeyAuth.setApiKeyPrefix("Token");

    DatabasesStreamingApi apiInstance = new DatabasesStreamingApi(defaultClient);
    LocalDate date = LocalDate.parse("2026-10-01"); // LocalDate | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints.
    Long offset = 0L; // Long | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one.
    Long limit = 100L; // Long | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own.
    try {
      String result = apiInstance.streamThreatFeedMalware(date, offset, limit);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling DatabasesStreamingApi#streamThreatFeedMalware");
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
| **date** | **LocalDate**| yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints. | |
| **offset** | **Long**| Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] |
| **limit** | **Long**| Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] |

### Return type

**String**

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Plain CSV text, streamed as the file is read |  -  |
| **4XX** | Error response (4XX) |  -  |

<a id="streamThreatFeedMalwareSample"></a>
# **streamThreatFeedMalwareSample**
> String streamThreatFeedMalwareSample(offset, limit)

Stream a sample of the malware threat feed (CSV)

Streams a fixed sample of the malware threat feed. No API key and no date are needed, so it is the quickest way to check the schema. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

### Example
```java
// Import classes:
import com.whoisfreaks.client.ApiClient;
import com.whoisfreaks.client.ApiException;
import com.whoisfreaks.client.Configuration;
import com.whoisfreaks.client.model.*;
import java.io.File;
import java.time.LocalDate;
import java.util.List;
import com.whoisfreaks.client.api.DatabasesStreamingApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://api.whoisfreaks.com");

    DatabasesStreamingApi apiInstance = new DatabasesStreamingApi(defaultClient);
    Long offset = 0L; // Long | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one.
    Long limit = 100L; // Long | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own.
    try {
      String result = apiInstance.streamThreatFeedMalwareSample(offset, limit);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling DatabasesStreamingApi#streamThreatFeedMalwareSample");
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
| **offset** | **Long**| Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] |
| **limit** | **Long**| Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] |

### Return type

**String**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Plain CSV text, streamed as the file is read |  -  |
| **4XX** | Error response (4XX) |  -  |

<a id="streamThreatFeedPhishing"></a>
# **streamThreatFeedPhishing**
> String streamThreatFeedPhishing(date, offset, limit)

Stream the daily phishing threat feed (CSV)

Streams the daily phishing threat feed for a given date. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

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
import com.whoisfreaks.client.api.DatabasesStreamingApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://api.whoisfreaks.com");
    
    // Configure API key authorization: ApiKeyAuth
    ApiKeyAuth ApiKeyAuth = (ApiKeyAuth) defaultClient.getAuthentication("ApiKeyAuth");
    ApiKeyAuth.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //ApiKeyAuth.setApiKeyPrefix("Token");

    DatabasesStreamingApi apiInstance = new DatabasesStreamingApi(defaultClient);
    LocalDate date = LocalDate.parse("2026-10-01"); // LocalDate | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints.
    Long offset = 0L; // Long | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one.
    Long limit = 100L; // Long | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own.
    try {
      String result = apiInstance.streamThreatFeedPhishing(date, offset, limit);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling DatabasesStreamingApi#streamThreatFeedPhishing");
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
| **date** | **LocalDate**| yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints. | |
| **offset** | **Long**| Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] |
| **limit** | **Long**| Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] |

### Return type

**String**

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Plain CSV text, streamed as the file is read |  -  |
| **4XX** | Error response (4XX) |  -  |

<a id="streamThreatFeedPhishingSample"></a>
# **streamThreatFeedPhishingSample**
> String streamThreatFeedPhishingSample(offset, limit)

Stream a sample of the phishing threat feed (CSV)

Streams a fixed sample of the phishing threat feed. No API key and no date are needed, so it is the quickest way to check the schema. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

### Example
```java
// Import classes:
import com.whoisfreaks.client.ApiClient;
import com.whoisfreaks.client.ApiException;
import com.whoisfreaks.client.Configuration;
import com.whoisfreaks.client.model.*;
import java.io.File;
import java.time.LocalDate;
import java.util.List;
import com.whoisfreaks.client.api.DatabasesStreamingApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://api.whoisfreaks.com");

    DatabasesStreamingApi apiInstance = new DatabasesStreamingApi(defaultClient);
    Long offset = 0L; // Long | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one.
    Long limit = 100L; // Long | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own.
    try {
      String result = apiInstance.streamThreatFeedPhishingSample(offset, limit);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling DatabasesStreamingApi#streamThreatFeedPhishingSample");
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
| **offset** | **Long**| Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] |
| **limit** | **Long**| Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] |

### Return type

**String**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Plain CSV text, streamed as the file is read |  -  |
| **4XX** | Error response (4XX) |  -  |

<a id="streamThreatFeedSpam"></a>
# **streamThreatFeedSpam**
> String streamThreatFeedSpam(date, offset, limit)

Stream the daily spam threat feed (CSV)

Streams the daily spam threat feed for a given date. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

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
import com.whoisfreaks.client.api.DatabasesStreamingApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://api.whoisfreaks.com");
    
    // Configure API key authorization: ApiKeyAuth
    ApiKeyAuth ApiKeyAuth = (ApiKeyAuth) defaultClient.getAuthentication("ApiKeyAuth");
    ApiKeyAuth.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //ApiKeyAuth.setApiKeyPrefix("Token");

    DatabasesStreamingApi apiInstance = new DatabasesStreamingApi(defaultClient);
    LocalDate date = LocalDate.parse("2026-10-01"); // LocalDate | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints.
    Long offset = 0L; // Long | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one.
    Long limit = 100L; // Long | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own.
    try {
      String result = apiInstance.streamThreatFeedSpam(date, offset, limit);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling DatabasesStreamingApi#streamThreatFeedSpam");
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
| **date** | **LocalDate**| yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints. | |
| **offset** | **Long**| Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] |
| **limit** | **Long**| Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] |

### Return type

**String**

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Plain CSV text, streamed as the file is read |  -  |
| **4XX** | Error response (4XX) |  -  |

<a id="streamThreatFeedSpamSample"></a>
# **streamThreatFeedSpamSample**
> String streamThreatFeedSpamSample(offset, limit)

Stream a sample of the spam threat feed (CSV)

Streams a fixed sample of the spam threat feed. No API key and no date are needed, so it is the quickest way to check the schema. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

### Example
```java
// Import classes:
import com.whoisfreaks.client.ApiClient;
import com.whoisfreaks.client.ApiException;
import com.whoisfreaks.client.Configuration;
import com.whoisfreaks.client.model.*;
import java.io.File;
import java.time.LocalDate;
import java.util.List;
import com.whoisfreaks.client.api.DatabasesStreamingApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://api.whoisfreaks.com");

    DatabasesStreamingApi apiInstance = new DatabasesStreamingApi(defaultClient);
    Long offset = 0L; // Long | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one.
    Long limit = 100L; // Long | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own.
    try {
      String result = apiInstance.streamThreatFeedSpamSample(offset, limit);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling DatabasesStreamingApi#streamThreatFeedSpamSample");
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
| **offset** | **Long**| Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] |
| **limit** | **Long**| Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] |

### Return type

**String**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Plain CSV text, streamed as the file is read |  -  |
| **4XX** | Error response (4XX) |  -  |

