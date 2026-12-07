

# SignupFraudIp

What the signup IP shows (IP Reputation). Absent when no ip was sent.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**address** | **String** | The IP as sent. |  [optional] |
|**isPublic** | **Boolean** | false for private or reserved IPs; then no IP lookup is made and private_ip is added. |  [optional] |
|**countryCode** | **String** | ISO 3166-1 alpha-2 country of the IP. |  [optional] |
|**countryName** | **String** | Country name. |  [optional] |
|**asn** | **String** | Autonomous system number. |  [optional] |
|**asOrganization** | **String** | Organization that owns the AS. |  [optional] |
|**asType** | **String** | Type of network, as reported by the IP Reputation API. |  [optional] |
|**threatScore** | **Integer** | 0 to 100; 50 or more adds elevated_threat_ip, 75 or more high_threat_ip. |  [optional] |
|**isVpn** | **Boolean** | VPN service. |  [optional] |
|**isProxy** | **Boolean** | Proxy. |  [optional] |
|**isResidentialProxy** | **Boolean** | Residential proxy network. |  [optional] |
|**isTor** | **Boolean** | Tor exit node. |  [optional] |
|**isRelay** | **Boolean** | Privacy relay egress, such as iCloud Private Relay. |  [optional] |
|**isAnonymous** | **Boolean** | Any anonymizer (VPN, proxy, Tor or relay). |  [optional] |
|**isKnownAttacker** | **Boolean** | Known source of attacks. |  [optional] |
|**isBot** | **Boolean** | Bot activity seen from this IP. |  [optional] |
|**isKnownGoodBot** | **Boolean** | A known good bot, such as a search engine crawler. |  [optional] |
|**isSpam** | **Boolean** | Associated with spam. |  [optional] |
|**isCloudProvider** | **Boolean** | Cloud or hosting provider. |  [optional] |
|**cloudProvider** | **String** | Name of the cloud provider, when known. |  [optional] |
|**isCorporateGateway** | **Boolean** | Corporate secure web gateway (Zscaler, Netskope...); lowers the score. |  [optional] |



