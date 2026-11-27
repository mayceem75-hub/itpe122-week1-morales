# Part A - Trace a URL

## A1. Server IP Address

Website: https://www.dorsu.edu.ph

Command used: nslookup www.dorsu.edu.ph

IPv4 Addresses:
- 104.21.30.104
- 172.67.172.191

IPv6 Addresses:
- 2606:4700:3036::ac43:acbf
- 2606:4700:3036::6815:1e68

## The journey of a URL

### 1. THE URL

A URL is the address of a website that we want to visit. In https://www.dorsu.edu.ph, HTTPS is the protocol, www.dorsu.edu.ph is the domain name, and / is the homepage path.

### 2. DNS Lookup

DNS converts the website's domain name into an IP address. In your DNS lookup, one of the IP addresses returned was 104.21.30.104.

### 3. Connection

The browser establishes a connection to the server using its IP address. The letter S in HTTPS means secure, which helps protect information through encryption.

### 4. HTTP Request

The  browser sends an HTTP request to the server to access the website. It uses the GET method and the path / to request the homepage.

### 5. HTTP Response

The server responds by sending a status code, headers, and HTML content. A status code of 200 means that the request was succesful.

### 6. Rendering

The browser processes HTML into the DOM and CSS into the CSSOM. It calculates the layout and paints the content on the screen. It also makes additional requests for images, CSS, and JavaScript to complete the webpage.






















