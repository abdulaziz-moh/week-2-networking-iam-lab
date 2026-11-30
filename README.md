# Networking and IAM Fundamentals

**Student:** Abdulaziz  
**Practice date:** November 29, 2026  
**Lab completed:** November 30, 2026  
**Environment:** Windows PowerShell

## 1. Local network

I ran `ipconfig` and used the **Wireless LAN adapter Wi-Fi** entry. Its IPv4 address was in the private `172.16.0.0/12` range. Its subnet mask was `255.255.255.0` and it listed an IPv4 default gateway on the local subnet. I recorded the exact device and gateway addresses and saved the original screenshot in my reviewer-only notes.

## 2. Subnet calculation

`10.0.0.0/24` has `2^(32-24) = 256` addresses. Dividing 256 by 4 gives 64 total addresses per subnet. Four subdivisions take two more prefix bits because `2^2 = 4`, making four `/26` subnets of `2^(32-26) = 64` addresses each. The first address is the network address and the last is the conventional broadcast address. Conventional host ranges exclude both, giving 62 hosts each. AWS reserves the first four addresses and the last, giving `64 - 5 = 59` assignable addresses per subnet. AWS VPC does not support broadcast.

| CIDR | Network address | Full range | Conventional host range | Conventional broadcast | AWS usable count |
|---|---|---|---|---|---:|
| 10.0.0.0/26 | 10.0.0.0 | 10.0.0.0–10.0.0.63 | 10.0.0.1–10.0.0.62 | 10.0.0.63 | 59 |
| 10.0.0.64/26 | 10.0.0.64 | 10.0.0.64–10.0.0.127 | 10.0.0.65–10.0.0.126 | 10.0.0.127 | 59 |
| 10.0.0.128/26 | 10.0.0.128 | 10.0.0.128–10.0.0.191 | 10.0.0.129–10.0.0.190 | 10.0.0.191 | 59 |
| 10.0.0.192/26 | 10.0.0.192 | 10.0.0.192–10.0.0.255 | 10.0.0.193–10.0.0.254 | 10.0.0.255 | 59 |

## 3. DNS

I ran `nslookup.exe -type=A example.com`. It returned the IPv4 addresses `172.66.147.243` and `104.20.23.154`. DNS lets my computer look up an address to contact using a name I can remember. The `A` record is the IPv4 record.

## 4. HTTPS

I opened `https://example.com` in my browser and saw the Example Domain page. I also ran `curl.exe -I https://example.com` and received `HTTP/1.1 200 OK`. HTTPS protects the connection with TLS and verifies the server's identity using certificates. DNS may succeed even when the network cannot reach the server, certificate verification fails, or the server has a problem.

## 5. HTTP status codes

| Status | Meaning | Example |
|---|---|---|
| 200 | OK | The server successfully returns the home page. |
| 301 | Moved Permanently | A site permanently moves a page to a new URL. |
| 403 | Forbidden | A request reaches a private S3 object without permission. |
| 404 | Not Found | The server has no page at the requested URL. |
| 500 | Internal Server Error | An unhandled application error prevents a response from being generated normally. |

A DNS failure occurs before the client has a usable address. A connection timeout means the client did not establish the connection before its deadline. A TLS certificate error occurs during identity verification on a reachable endpoint. An HTTP error status comes from a server or intermediary that received the HTTP request.

## 6. IAM policy

AWS Identity and Access Management (IAM) controls what a user or application is allowed to do in AWS. In the [policy](s3-read-policy.json), `Effect` is `Allow`. `Action` specifies `s3:GetObject`, which reads a known object. `Resource` uses an Amazon Resource Name (ARN) ending in `/*` to match objects inside `example-bucket`.

For example, this policy grants permission to download a known `lecture.pdf` from `example-bucket`. AWS denies requests by default when no applicable policy allows them. Listing contents requires a separate permission, `s3:ListBucket`, on the bucket ARN `arn:aws:s3:::example-bucket`. The lab policy grants only the object read permission.

Limiting actions and resources reduces the impact of a mistake or stolen session. Anyone who obtains usable AWS credentials can attempt actions allowed to that identity, so credentials belong outside the repository.

## 7. Troubleshooting

| Symptom | First place to check and why |
|---|---|
| Domain fails to resolve | DNS. Check the name and the resolver's answer. |
| Domain resolves but connection times out | Network connectivity. Check the route, firewall and reachability to the target port. |
| Browser displays a certificate warning | TLS. Inspect the host name, validity period and chain. |
| Site returns 404 | HTTP/application. Check the requested path and server routes. |
| EC2 reaches S3 but reads return AccessDenied | IAM/S3 authorization. Check the active role, exact action, object ARN and applicable policy denies. |
