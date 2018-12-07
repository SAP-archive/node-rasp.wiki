Node RASP intercepts each HTTP response from the server. For each response specific security-related HTTP headers are set automatically, based on the content type of the body and personal preferences. This ensures a safe client-server communication.

# Usage
The security headers are added to every request by default. If you want to change the default settings you can either set an environment variable, add a variable to your _package.json_ or change the variable directly on the _OutogingMessage_ prototype itself.

For instance, you can add the environment variable _securityHeader_ like following:
```
 export SECURITYHEADER="{ \"addHeaders\": true,
  \"headers\":
  { \"x-powered-by\": true,
    \"expect-ct\": true,
    \"strict-transport-security\": true,
    \"referrer-policy\": true,
    \"x-dns-prefatch-control\": true,
    \"x-permitted-cross-domain-policies\": false,
    \"x-content-type-options\": true,
    \"content-security-policy\": false,
    \"x-download-options\": true,
    \"x-frame-options\": true,
    \"x-xss-protection\": true,
    \"feature-policy\": false,
    \"public-key-pins\": false,
    \"cache-control\": false
   }
}"
```
This option works for node.js without having to use npm. However, a variable defined in the _package.json_ or directly on the _OutgoingMessage_ prototype overwrite the options in an environment variable.

Your _package.json_ for configuring the security headers looks like this:
```
{ "name": "application",
  "securityHeader":
  { "addHeaders": true,
    "headers":
    { "x-powered-by": true,
      "expect-ct": true,
      "strict-transport-security": true,
      "referrer-policy": true,
      "x-dns-prefatch-control": true,
      "x-permitted-cross-domain-policies": false,
      "x-content-type-options": true,
      "content-security-policy": false,
      "x-download-options": true,
      "x-frame-options": true,
      "x-xss-protection": true,
      "feature-policy": false,
      "public-key-pins": false,
      "cache-control": false
    }
  },
  "scripts": { "start": "node index.js" }
}
```
One can either turn off the whole feature by setting the _addHeaders_ variable or change the settings for specific headers. Run your server with `npm start`, otherwise the _package.json_ won't be loaded.

You can also change the default options for the security header directly on the _OutgoingMessage_ prototype. For instance, disabling all security headers would work like follows:
```
OutgoingMessage.prototype.setSecurityHeaders({ 'addHeaders': false });
```

# Security Headers
There are multiple security headers for HTTP communication. Some are useful for a broad variety of content types. Others are only applicable for HTML-based communication. In the following table, different security headers are listed. For each security header a short description is presented and its usage for different content types is shown. The presented configuration is a trade-off between compatibility and security.

| **Header** | **Value** | **Description** | **All HTTP** | **HTML** |
|------------------------------------------------|-------|-------------|:--------------------------------------:|:-------------------------:|
| Expect-CT | _max-age=86400; enforce_ | Browsers expects certificate transparency. | X | X |
| Strict-Transport-Security (HSTS) | _max-age=31536000; includeSubdomains_ | Keep users on HTTPS. | X | X |
| Referrer-Policy | _same-origin_| Restrict referrer headers. | X | X |
| X-Content-Type-Options | _nosniff_ | Prevents browsers from sniffing the content-type. | X | X |
| X-DNS-Prefatch-Control | _off_ | Disable browsers’ DNS prefetching. | X | X |
| X-Powered-By | ~~delete~~ | Indicates what technology powers the server. | X | X |
| X-Download-Options | _noopen_ | Prevent from executing downloads in site’s context. |  | X |
| X-Frame-Options | _deny_| Prevents your webpage from being put in an iframe. |  | X |
| X-XSS-Protection | _1; mode=block_ | Basic protection against XSS. |  | X |
| X-Permitted-Cross-Domain-Policies | e.g. _none_ | Permission to handle data across domains. |  |  |
| Content-Security-Policy | e.g. _script-src 'self'; object-src 'self'_ | Whitelist of things that are allowed on the webpage. |  |  |
| Feature-Policy | e.g. _vibrate 'none'; geolocation 'none'_ | Deny the use of browser features. |  |  |
| Public-Key-Pins | e.g. _pin-sha256=\"klO23nT2ehFDXCfx 3eHTDRESMz3asj1muO+4aIdjiuY=\"; max-age=2592000; includeSubDomains_ | Prevent person-in-the-middle attacks. |  |  |
| Cache-Control<br/> Surrogate-Control<br/> Pragma<br/> Expires | e.g. _nocache_ | Disables browser caching. |  |  |