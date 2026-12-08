# Wireshark: Analysing HTTP and HTTPS

## Introduction

Wireshark is a network protocol analyser. It allows an analyst to inspect packets captured from a network or stored in a capture file.

A PCAP or PCAPNG file stores captured packet information. PCAPNG is a common capture format that can contain packet records and additional capture metadata.

This lesson focuses on understanding HTTP and HTTPS traffic and interpreting what can and cannot be concluded from a packet capture.

## Wireshark layout

The main interface commonly contains:
- **Packet List:** A row for each packet, with fields such as number, time, source, destination, protocol, length, and information.
- **Packet Details:** A structured breakdown of the selected packet's protocol fields.
- **Packet Bytes:** The packet's bytes, shown in hexadecimal and text where possible.

Selecting a packet in the Packet List allows its details to be examined in the lower panes.

## Display filters

Display filters show only packets matching a condition. They do not delete or modify packets in the original capture.

Examples:

```text
http
http.request
http.response
tls
dns
tcp
udp
ip.addr == 192.0.2.10
```

A filter such as `http` displays packets Wireshark identifies as HTTP. A filter such as `tls` displays packets identified as TLS.

## HTTP fundamentals

HTTP is an application-layer protocol using a request-response model:
1. A client, such as a browser, sends a request.
2. A server processes the request.
3. The server sends a response.

Common methods:
- `GET`: Requests a resource.
- `POST`: Sends information to a server, commonly form or submitted data.
- `PUT`: Requests creation or replacement of a resource, depending on the server.
- `DELETE`: Requests deletion of a resource.

Methods do not themselves provide encryption.

HTTP request details may include a method, URI/path, Host header, User-Agent, Accept header, and cookies. A response may include a status code, headers, and body.

Common status codes:
- `200 OK`: The server returned a successful response for that request.
- `301 Moved Permanently` and `302 Found`: Redirection responses.
- `400 Bad Request`: The server reports a request problem.
- `401 Unauthorized`: Authentication is required or has not been accepted.
- `403 Forbidden`: The server refuses the request.
- `404 Not Found`: The requested resource was not found.
- `500 Internal Server Error`: Server-side error.
- `503 Service Unavailable`: Service is temporarily unavailable or unable to handle the request.

A `200 OK` response does not automatically prove a successful login. A `302 Found` response indicates redirection; it does not by itself establish why the redirect occurred or whether authentication succeeded.

## HTTPS and TLS

HTTPS is HTTP carried over Transport Layer Security (TLS). TLS provides confidentiality, integrity, and server authentication through certificate validation.

A simplified TLS connection setup includes negotiation of supported settings, certificate presentation/validation where applicable, key establishment, and the start of encrypted application data.

TLS uses symmetric encryption for efficient protection of application data. Public-key cryptography supports parts of authentication and key establishment, depending on the TLS version and negotiated method.

A certificate contains information such as subject, issuer, validity period, public key, and digital signature. A valid certificate helps authenticate a server identity, but does not guarantee that the website itself is honest or harmless.

Without authorised decryption, Wireshark generally cannot display the contents of encrypted TLS application data. Some metadata and handshake information may still be visible. TLS 1.3 encrypts more of the handshake than earlier TLS versions.

## Comparing HTTP and HTTPS

| Feature | HTTP | HTTPS |
|---|---|---|
| Common port | TCP 80 | TCP 443 |
| Transport encryption | Not provided by HTTP itself | Provided by TLS |
| Application content in capture | Often readable | Normally encrypted without authorised decryption |
| Integrity protection | Not provided by HTTP itself | Provided by TLS |
| Server authentication | Not provided by HTTP itself | Supported through certificate validation |

Ports 80 and 443 are common conventions, not absolute proof of the protocol or application.

HTTPS does not guarantee a site is legitimate, and seeing HTTP does not by itself prove malicious activity. Analysts must examine context.

## SOC interpretation

A SOC analyst may investigate:
- Unexpected HTTP requests or destinations.
- Unusual request methods or paths.
- Repeated failures or unusual redirects.
- Sensitive information exposed over unencrypted HTTP.
- Unusual TLS destinations or connection patterns.
- Certificate or handshake errors.
- Correlation with DNS, firewall, proxy, endpoint, and authentication logs.

Always separate packet-level observations from interpretations. Do not infer successful authentication or compromise from a status code alone.

## Practical findings recorded during the training capture

The practical used a supplied PCAPNG training capture. The observations are documented separately in `../Practicals/05_Wireshark_HTTP_HTTPS_Investigation.md`.

The capture contained 1,068 packets. The `http` display filter displayed six packets. Observed protocol labels included WireGuard, ARP, ICMP, SSDP, DNS, TCP, HTTP, TLSv1.3, mDNS, and QUIC.

The HTTP traffic included GET and POST requests and responses including `200 OK` and `302 Found`. A GET request showed host `demo.testfire.net` and path `/login.jsp`. A POST request was followed by a `302 Found` response with a `Location` value of `login.jsp`. The capture also included TLS application data whose contents were not readable in the ordinary packet view.

These observations do not establish whether any login succeeded, whether credentials were valid, or whether a system was compromised.

## Common mistakes

- Confusing a response packet with a request packet.
- Expecting an HTTP method to appear in a response packet.
- Treating `200 OK` as proof of login success.
- Treating `302 Found` as proof of authentication success.
- Assuming a TLS Application Data packet should display readable page content.
- Assuming HTTPS means the destination is trustworthy.
- Sharing captured usernames, passwords, cookies, or session tokens.
- Forgetting that a display filter hides unmatched packets from the view but does not remove them from the capture.

## Knowledge check

1. What is Wireshark primarily used for?
   - A. Analysing captured network packets
   - B. Creating user accounts
   - C. Editing firewall policies automatically
   - D. Replacing antivirus

2. What does the `http` display filter do?
   - A. Deletes all non-HTTP packets
   - B. Shows packets Wireshark identifies as HTTP
   - C. Decrypts HTTPS traffic
   - D. Changes the original capture

3. Which HTTP method commonly submits form information?
   - A. GET
   - B. POST
   - C. TRACE only
   - D. CONNECT only

4. What does `302 Found` indicate?
   - A. A redirection response
   - B. A guaranteed successful login
   - C. A confirmed compromise
   - D. A TLS certificate

5. Why is TLS Application Data normally unreadable in a packet capture?
   - A. The packet is always empty
   - B. The application content is encrypted
   - C. Wireshark cannot display TCP
   - D. The server has no IP address

## Answer key

1. A
2. B
3. B
4. A
5. B

## Completion checklist

- [ ] I can identify the main Wireshark panes.
- [ ] I can apply basic display filters.
- [ ] I understand HTTP requests, responses, methods, and status codes.
- [ ] I understand the purpose of TLS and why HTTPS content is normally encrypted.
- [ ] I can distinguish observations from conclusions in a packet investigation.
- [ ] I know not to expose captured credentials or session tokens.
