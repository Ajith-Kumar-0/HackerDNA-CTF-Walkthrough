# spoof--hackerDNA-writeups-walkthrough

# Spoof! -- CTF Writeup

https://hackerdna.com/labs/spoof


## Challenge Overview

The objective of this challenge was to bypass an IP-based access restriction implemented on a web application and retrieve the hidden flag.

The application only allows connections from the internal company network IP.

---

## Target Information

Target IP:
```
54.xxx.xxx.xxx
```

When accessing the web server through a browser, the following message appeared:

```
TechSolutions

Your IP: 152.xx.xx.xxx

You are not connecting from company network (54.xxx.xxx.xxx)
```

This clearly indicates that the web application checks the client IP address and only allows access if the request originates from the internal company network.

---

## Vulnerability Analysis

Many web applications run behind reverse proxies or load balancers.

To forward the original client IP address, they use HTTP headers such as:

- X-Forwarded-For
- X-Real-IP

If the server blindly trusts these headers, attackers can manipulate them to spoof their IP address.

This vulnerability is known as:

**IP Spoofing via HTTP Headers**

---

## Exploitation

To exploit this misconfiguration, we can manually set the `X-Forwarded-For` header using curl.

### Command Used

```bash
curl -v -L -H "X-Forwarded-For: 54.xxx.xxx.xxx7" http://54.xxx.xxx.xxx
```

### Command Explanation

| Option | Description |
|------|-------------|
| curl | Command-line HTTP client |
| -v | Shows verbose output |
| -L | Follow redirects |
| -H | Adds custom HTTP header |
| X-Forwarded-For | Spoofs the client IP |

---

## Result

After sending the request with the spoofed header, the server believed that the request originated from the company network.

The response returned the **flag**, confirming that the access control was successfully bypassed.

---

## Root Cause

The web application trusted the `X-Forwarded-For` header without validating the request source.

Since HTTP headers can be manipulated by users, this allowed attackers to impersonate trusted IP addresses.

---

## Mitigation

To prevent this vulnerability:

- Do not trust client-supplied headers directly
- Only accept forwarded headers from trusted reverse proxies
- Implement authentication instead of IP-based restrictions
- Validate requests at the network level (firewalls)

---

## Conclusion

This challenge demonstrates how improper handling of HTTP headers can lead to access control bypass.

By simply modifying the `X-Forwarded-For` header using curl, it was possible to impersonate the internal company network and retrieve the flag.

---
