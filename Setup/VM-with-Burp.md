For this setup to practice traffic capture and modification, Kali is the choice within VirtualBox. Within Kali, the community 
edition of Burpsuite will be used to capture the packets, and our proxy. 

## Burpsuite Configuration

```
GET / HTTP/1.1
Host: www.google.com
User-Agent: Mozilla/5.0 (<windowing system>; <OS> <CPU architecture>; Gecko/20100101) Gecko/20100101 Firefox/153.0
Accept: text/html,application/xhtml+xml,application/xml;q=0.9,*/*;q=0.8
Accept-Language: en-US,en;q=0.9
Accept-Encoding: gzip, deflate, br
Upgrade-Insecure-Requests: 1
Sec-Fetch-Dest: document
Sec-Fetch-Mode: navigate
Sec-Fetch-Site: none
Sec-Fetch-User: ?1
Priority: u=0, i
Te: trailers
Connection: keep-alive
```
```
POST /submit/firfox-desktop/quick-suggest/1/<unique telemetry document UUID> HTTP/1.1
Host: incoming.telemetry.mozilla.org
User-Agent: Mozilla/5.0 (<windowing system>; <OS> <CPU architecture>; rv:<browser engine version>) Gecko/20100101 Firefox/153.0
Accept: */*
Accept-Language: en-US,en;q=0.9
Accept-Encoding: gzip, deflate, br
Date: <client request timestamp>
Content-Length: 853
X-Telemetry-Agent: <telemetry SDK>/<SDK version> (<SDK runtime language> on <operating system>)
Content-Type: application/json; charset=utf-8
Content-Encoding: gzip
Sec-Fetch-Dest: empty
Sec-Fetch-Mode: no-cors
Sec-Fetch-Site: none
Priority: u=4
Te: trailers
Connection: keep-alive
```
