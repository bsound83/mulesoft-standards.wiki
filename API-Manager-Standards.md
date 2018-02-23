The API Manager extension allows management of APIs.

#Policies
Setting up policies allow management through many options. Default option for MAC is SLA limit. This allows for traffic to be managed by a service level agreement limit, such as 100 requests in a minute. 

Settings for the policy (this sets authentication through the header using Basic Authentication):
```
clientID: #[authorization = message.inboundProperties['authorization']; if (authorization == null) return ''; base64token = authorization.substring(6); token = new String(org.apache.commons.codec.binary.Base64.decodeBase64(base64token.getBytes())); delim = token.indexOf(':'); clientId = delim == -1 ? '' : token.substring(0, delim); return clientId ]

clientSecret: #[authorization = message.inboundProperties['authorization']; if (authorization == null) return ''; base64token = authorization.substring(6); token = new String(org.apache.commons.codec.binary.Base64.decodeBase64(base64token.getBytes())); delim = token.indexOf(':'); clientSecret = delim == -1 ? '' : token.substring(delim+1); return clientSecret ]

```