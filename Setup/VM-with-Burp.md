For this setup to practice traffic capture and modification, Kali is the choice within VirtualBox. Within Kali, the community 
edition of Burpsuite will be used to capture the packets, and our proxy. 

## Burpsuite Configuration
Once the Kali VM is setup, let's get into Burpsuite. Once confirmed that we want to use the community edition, it will bring us to a project page if a saved project if already saved on the system. Since there isn't a saved project, we just click on next, and then on *Start Burp*. 

![Burp-Interface](./Photos/burp-intercept-page.png)

Once the interface comes up, we can configure the proxy. We can either click on the open browser button in the top right, as Burp has a configuration to work automatically with some browser. You can also configure your chosen browser to work with Burp. For this, I chose Firefox. To configure Burp into Firefox follow the following steps: 

1. Open firefox and go into the browser settings under **Settings > Privacy > Advanced Settings > Proxy Settings > Configure Proxy**
2. Choose the option *Manual proxy configuration* and enter the localhost IP address (127.0.0.1) over port 8080, and check the box that says *Also use this proxy for HTTPS*.

 ![Mozilla-Firefox-Proxy](./Photos/proxy-config.png) 

3. Next, we need to install Burp's Certificate Authority *(CA)* into Firefoxso that Burp can read Firefox's HTTPS encrypted traffic. After the proxy is set, Burp is running, and intercepting is on, open a new tab in Firefox and type in the link *http://burp/* and the following image should show:

![Burp-cert](./Photos/localhost-cert-file-download.png) 

Click on the *CA CERTIFICATE* text in the to right right and save the file onto the VM. 
- Once saved, go back to the settings under **Settings > Privacy > Advanced Settings > Certificates> Manage Certificates**. Click on *Import* and add the Certificate file that was downloaded. Click done and restart Firefox.

![Firefox-Cert-Manager](./Photos/firefox-cert-manager.png) 

4. When reopend, reverify that Intercept is on within Burp, and search in Firefox for *https://www.google.com*. Check within Burp after searching we should start to see individual requests come in. Here is an example of what it looks like in Burp under the HTTP history tab:

![Firefox-Cert-Manager](./Photos/GET-Requests.png) 

We can also investigate the details of these GET requests that look like the one below: 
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
As opposed to GETs, we also can receive POST requests like this one: 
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
