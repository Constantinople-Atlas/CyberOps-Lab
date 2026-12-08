# Practical: Wireshark HTTP and HTTPS Investigation

## Exercise type

Analysis of a supplied training PCAPNG capture. This report records observations made during the exercise. It does not reproduce captured form values, usernames, passwords, cookies, or session tokens.

## Objectives

- Open and inspect a packet capture in Wireshark.
- Identify protocols present in the capture.
- Apply an HTTP display filter.
- Inspect HTTP requests and responses.
- Identify a TLS application-data packet and understand why its content is encrypted.
- Separate observations from conclusions.

## Capture overview

| Item | Observation |
|---|---|
| File format | PCAPNG |
| Total packets | 1,068 |
| Display filter used | `http` |
| Packets displayed by `http` filter | 6 |

Protocol labels observed included WireGuard, ARP, ICMP, SSDP, DNS, TCP, HTTP, TLSv1.3, mDNS, and QUIC.

## HTTP investigation

The `http` display filter was applied and six packets were displayed.

The HTTP traffic included:
- GET request.
- POST request.
- `HTTP/1.1 200 OK` response.
- `HTTP/1.1 302 Found` response.

### GET request

The selected GET request showed:
- Host: `demo.testfire.net`
- Request path: `/login.jsp`

The corresponding URL was:

```text
http://demo.testfire.net/login.jsp
```

This records the destination and path observed in the training capture. It does not establish what a user successfully accessed.

### POST request and redirect

A POST request was observed in packet 993. The next packet, 994, was an `HTTP/1.1 302 Found` response with a `Location` value of `login.jsp`.

A 302 response indicates redirection. It does not, by itself, establish successful authentication. The actual submitted form values are intentionally omitted from this report.

### 200 OK response

An `HTTP/1.1 200 OK` response was also observed. The method was not displayed in that response packet because HTTP methods are part of request messages, not response messages.

A 200 response means the server returned a successful response for that request. It does not prove that a login succeeded or that a protected account was accessed.

## HTTPS/TLS observation

A TLS packet was selected and the packet details showed an Application Data record. The application content was not readable in the ordinary packet view.

This is consistent with TLS protecting application data through encryption. Without authorised decryption material and an approved analysis process, the analyst should not expect the content to appear as readable HTTP text.

## Findings and limitations

### Confirmed observations

- The capture was in PCAPNG format and contained 1,068 packets.
- The `http` display filter displayed six packets.
- Several protocol labels were present, including HTTP and TLSv1.3.
- HTTP GET and POST requests were observed.
- HTTP responses included `200 OK` and `302 Found`.
- The GET request showed host `demo.testfire.net` and path `/login.jsp`.
- Packet 994 followed POST packet 993 and contained a 302 response with `Location: login.jsp`.
- A TLS Application Data packet was observed and its application content was not readable in the packet view.

### What the evidence does not establish

- Whether any submitted username or password was valid.
- Whether authentication succeeded.
- Whether an account was accessed.
- Whether any data was stolen.
- Whether the traffic represented malicious activity.
- Whether a system was compromised.

## Conclusion

The supplied training capture was successfully opened and analysed in Wireshark. The HTTP filter exposed a small set of HTTP packets, including GET and POST requests and 200 and 302 responses. The GET request identified `demo.testfire.net` and `/login.jsp`. A POST request was followed by a redirect response, but the redirect does not prove successful authentication. A TLS Application Data packet was also observed, with its content unreadable due to encryption. The exercise demonstrated how to identify HTTP activity, interpret response packets carefully, and recognise the limits of encrypted traffic analysis.

## Privacy and evidence handling

Captured form data can contain credentials or session information. Such values should not be copied into chat, public reports, screenshots, or a public GitHub repository. Do not test captured credentials against any account or service. If an instructor requires sensitive values for an authorised assignment, use only the approved private submission process and ask for clarification if the safe handling requirements are unclear.

## Completion checklist

- [x] Opened the supplied PCAPNG capture.
- [x] Recorded the packet count.
- [x] Identified protocol labels.
- [x] Applied the `http` display filter.
- [x] Inspected GET and POST requests.
- [x] Inspected HTTP responses.
- [x] Observed TLS Application Data.
- [x] Recorded limitations and avoided exposing submitted form values.
