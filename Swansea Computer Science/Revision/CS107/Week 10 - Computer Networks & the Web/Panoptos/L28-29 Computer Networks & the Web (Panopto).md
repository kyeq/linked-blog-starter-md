---
module: CS107
week: 10
lecture: 28-29
title: "Computer networks (history, topologies, gateways, firewalls, the internet, packet switching, OSI & TCP/IP, ports, IP addresses, DNS) and the web (URLs, browsers, cookies, HTML, CSS, dynamic content, XML)"
source: Panopto recording "Lecture 28 29" (~98 min, Troy Astarte, double session with a break). Transcribed locally with Whisper (the Panopto captions were garbled)
tags: [CS107, CS107/week10, panopto, networks, internet, tcp-ip, osi, dns, ip-address, web, html, css, xml, revision]
---

# L28-29 · Computer Networks & the Web (Panopto notes)

> [!summary] In one minute
> **Networks** were built to **share resources** (hardware and data), not originally for messaging. Small networks grew into **networks of networks: the internet**. **Terms:** nodes, hosts, **protocols**, **client–server vs peer-to-peer**, **LAN / WAN / MAN**, **ring / star / bus** topologies. A **gateway (router)** sits between networks, for **security** (firewall) and **address translation (NAT)**. A **firewall** filters traffic by protocol, port and address under an **access control policy**. The internet grew out of regional networks plus **ARPANET**. Its **backbone** is mostly undersea fibre, and **ISPs** sell access. **Modems** turn bits into sound on phone lines → **DSL** → **fibre**. **Bandwidth ≠ speed**. **Packet switching** (**Donald Davies**, from Treorchy in the Rhondda): split data into packets with headers, which can travel by any route in any order and are reassembled at the far end. **OSI** is a 7-layer reference model. **TCP/IP** is the practical 4-layer version (Cerf & Kahn). **TCP** is reliable (handshake), **UDP** is fast. **ping / traceroute**. **Ports:** HTTP 80, HTTPS 443, SSH 22, Telnet 23. **IPv4** = 4 bytes (e.g. 192.168.1.x at home), running out → **NAT** and **IPv6**. **Dynamic vs static** addresses. **DNS** maps hostnames to IPs, so it must be secured. Domains read **specific → general**, with the **TLD last**. **Web:** pages, links, sites, **URLs**, browsers and servers, **search engines** (PageRank), **cookies**, analytics. **HTML** (Berners-Lee, CERN) describes **structure**: `<!DOCTYPE html>`, `<head>/<title>`, `<body>`, `<p>`, `<a href>`, `<b><i><u><s>`, `<br>`, `<h1>…`, `<ul>/<ol>/<li>`, `<img src alt title>`. **CSS** describes **presentation**, cascading external → `<style>` → inline. **Dynamic content:** client-side **JavaScript** (DOM), server-side **PHP/JSP** (often with a database). **XML** has **your own tags**, with a **DTD** for structure and **XSL** for transformations.

**Lecture notes:** [[L28-29 Computer Networks & the Web]] · **Prev:** [[L27 Mergesort & Quicksort (Panopto)]] · **Next:** [[L30 Module Review & Exam Preparation (Panopto)]] · **Transcript:** [[transcripts/Lecture 28 29|Lecture 28-29 transcript]]

---

# Part 1: Computer networks

## 1. Why networks? `[02:02]`
- The motivation was the same as for timesharing: **expensive equipment shouldn't sit idle**. **Share resources** (peripherals, data, computation) across a building or business.
- Early "networks" were one central computer with peripherals on thick cables (run under false floors). Computers were connected to each other in the **1970s**. **Human messaging wasn't the original driver**: phone, telegram and fax already did that.
- By the **late 1970s**, networks spanned sites and cities, becoming **networks of networks** (hence "**inter-net**").
- Early long-distance links used **phone lines**. To cut costs, data went by a **local call to a regional hub**, then crossed the country **at night** when rates were cheaper.

## 2. Basic terms `[06:14]`
| Term | Meaning |
|---|---|
| **Network** | computing devices connected for a purpose, by **wire** (the backbone) or **wireless** (radio) |
| **Node** | anything on the network: an end device *or* a router |
| **Host** | an **end device** (a router is a node, not usually called a host) |
| **Protocol** | the **rules** for how data is formatted, sent and processed |
| **Client–server** | a **server** provides a resource (e.g. a **file server**) and responds to requests from **clients** |
| **Peer-to-peer (P2P)** | **decentralised**: a file is split into pieces spread across peers, and a directory says who holds which pieces. Associated with file sharing, but also used in **open source** and for **resilience** (there's no central server to take down) |

### Network sizes and topologies `[10:23]`
- **LAN** (local area network) → **MAN** (metropolitan area network: a campus or city, mostly an infrastructure concern) → **WAN** (wide area network, usually connecting LANs). Don't confuse a WAN with a **WLAN** (wireless LAN).
- **Topologies:**
  - **Ring**: hosts in a circle. Messages go either way round.
  - **Star**: a central host or hub.
  - **Bus**: a shared line with hosts branching off.
  - Real networks are messier hybrids.

## 3. Gateways and firewalls `[12:25]`
A **gateway** (usually a **router**) manages traffic between one network and another, e.g. your home LAN and your ISP's network. **Why one gateway?**
1. **Security:** a strong **firewall** at the boundary lets traffic *inside* the LAN be trusted with less overhead. (Attackers try to get inside and pose as trusted hosts.)
2. **Translation:** it centralises the work of **network address translation (NAT)** between local and external addresses. This is why game consoles sometimes need router configuration.

**A firewall filters traffic** by rules: allowed **protocols and ports** (e.g. web and email open, most others closed. You may need to **open a port** for a game), **address filtering**, and packet-size limits. Together these form the **access control policy**. *Tip: look through your home router's settings.*

## 4. The internet `[18:31]`
- **Technically**, the internet is the **network infrastructure** that connects hosts worldwide. Colloquially it also covers the services on it (the web, …).
- It grew from regional and national networks plus **ARPANET** (funded by the US **Advanced Research Projects Agency**, linking research and military sites). ARPANET's creators **opposed commercial use**: they saw it as critical (even nuclear-resilient) infrastructure that commercial traffic would flood.
- **Backbone:** very high-bandwidth links between countries and regions, mostly **undersea fibre-optic cables**. An **ISP** (internet service provider) sells you access.

### Physical connections `[21:30]`
- **Modem** (**mo**dulator–**dem**odulator) turns bits into **sound** on phone lines. Early ones used an **acoustic coupler**: a cradle that the phone handset sat in.
- **DSL** (digital subscriber line) uses **dedicated** data lines. Now **optical fibre** is laid specially.
- There's a big **urban/rural connectivity gap**, especially in developing countries.
- **Bandwidth vs speed:** "faster" internet mostly means more **bandwidth** (data per unit time), not faster signals. Think of a **wider pipe**, not faster water. (Fibre does carry light rather than electrical signals, which helps a little.)

## 5. Packets and packet switching `[25:00]`
- Don't send 300 MB as one block. **Split the data into packets**, each with **headers / metadata**: size, encoding, **sequence number**, source, destination, maybe encryption.
- **Packet switching** (**Donald Davies**, from Treorchy in the Rhondda Valley): send packets into the network and **let each node choose the best next hop**. Packets may take **different routes** and **arrive out of order**. They're **reassembled** at the destination.

## 6. Protocols: OSI and TCP/IP `[28:50]`
- Protocols ensure **agreement**. If I send 32-byte packets and you expect 64-byte ones, you'll read metadata as payload.
- Proprietary vendor protocols gave way to **open standards** so that different vendors' networks could interconnect.

| OSI layer (7 → 1) | Unit / role | TCP/IP layer |
|---|---|---|
| 7 **Application** | the user's app (e.g. an email client) | **Application** |
| 6 **Presentation** | formatting data for display | ↑ |
| 5 **Session** | establishing connections, some encryption | ↑ |
| 4 **Transport** | **TCP vs UDP**: reliability vs speed | **Transport** |
| 3 **Network** | routing **between** networks | **Internet** |
| 2 **Data link** | **frames** within a LAN | **Network access / link** |
| 1 **Physical** | **bits** on the medium | ↑ |
- **OSI = the abstract reference model (a specification)**. **TCP/IP = the practical implementation**, with 4 layers. Together the layers form a **protocol stack**: data is wrapped going down at the sender and unwrapped going up at the receiver.
- **TCP** splits data into packets, **reassembles** them, and is **reliable**: a **handshake** first (agreeing versions and encryption), plus error detection and acknowledgements. **IP** **routes** packets between networks. Designed by **Vint Cerf and Bob Kahn** (Turing Award).
- **UDP** is **faster but unreliable** (no receipts), so it suits **time-critical streaming**.
- **ping** sends a tiny packet to check a host is reachable and how long the round trip takes. **traceroute** also shows the **route** the packets take.

### Application protocols and ports `[36:00]`
| Protocol | Use | Port |
|---|---|---|
| **HTTP** | web documents | **80** |
| **HTTPS** | HTTP + SSL/**TLS** encryption | 443 |
| **SMTP** | sending email | 25 |
| **FTP** | file transfer | 20/21 |
| **Telnet** | (insecure) remote login | 23 |
| **SSH** | secure remote login | **22** |
- A **port** is just a **number identifying a type of communication** (the name comes from "opening holes" in the firewall). *Knowing HTTP = 80 is enough, according to the lecture.*

> [!warning] Correction
> The lecture says SSH uses the Telnet port, 23. In fact **SSH uses port 22**. Telnet is 23. To SSH into a machine, the firewall must allow **22**.

## 7. Addressing `[37:10]`
- A host has a **hostname** (human-readable) and an **IP address** (machine-readable). There are also lower-level **MAC addresses**.
- **IPv4** = **4 bytes** written as dotted decimals, e.g. `192.168.1.8`. On a simple home network, the first three bytes identify the **network** and the last one the **device**. *(More generally, a **subnet mask** sets where that split falls.)*
- **Home LANs** typically use **192.168.1.x** (sometimes 192.168.0.x). The router admin page is usually at **192.168.1.1** (check the sticker on it). Its device list shows the **local addresses** it has assigned. One byte gives **~254 usable** device addresses.
- **IPv4 is running out.** Two fixes:
  - **NAT**: a whole home (or university) shares a **few external IPs**, with unique **internal** addresses inside.
  - **IPv6**: much longer addresses. It runs **in parallel** with IPv4, but the full switch hasn't happened yet.
- **Dynamic** addresses (the default) are reassigned after a while, so your laptop's address can change. **Static** addresses are fixed by configuration.
- IPv4 addresses are allocated **in blocks** to organisations and regions by a few authorities.

### DNS `[43:27]`
- **The Domain Name System** translates **hostnames → IP addresses**. Your computer asks a **DNS server** for `swansea.ac.uk`'s IP, *then* requests that IP.
- There are relatively few DNS servers, and they **must be highly secured**: a compromised one could point bank hostnames at attackers' servers.
- **Registrars** (e.g. Mythic Beasts) register domain names into DNS. **Domain squatting** = buying likely-valuable names cheaply to resell at a markup.
- **Reading a name:** `host.swansea.ac.uk` goes from **most specific to least specific**: a host, in the subdomain `swansea`, in the UK academic domain `.ac.uk`, with **top-level domain** `.uk`. Some domains are **restricted** (only UK academic institutions can register `.ac.uk`).
- **TLDs:** country codes (`.au`, `.br`, `.ca`, `.uk`, `.wales`, `.cymru`). Originally US-only generic ones (`.edu`, `.gov`, `.mil`, `.com`, `.net`, `.org`. **`.gov` is still US-government only**). Newer "exotic" ones (`.ninja`…) are cheaper.

# Part 2: The World Wide Web

## 8. Web concepts `[51:53]`
| Term | Meaning |
|---|---|
| **Web page** | a document containing or referencing data |
| **Link** | a connection between pages |
| **Website** | a collection of related pages joined by links |
| **URL** | Uniform Resource Locator = **hostname / path** to a file, e.g. `example.com/students.html`. **RESTful** URLs treat path parts as **input to a server program**, not real folders |
| **Browser / server** | the browser **requests** a page and the server **responds**. You don't really "visit" a site: **it comes to you** |
| **Search engine** | ranks sites. Google's **PageRank** weighs the quality and quantity of **incoming links** (complicated by paid placement and data use) |
| **Cookie** | a small **text file stored locally** with info about your visits, sent along with your requests. **Tracking cookies** work across sites. Useful functionally, but heavily used for advertising |
| **Web analytics** | where visitors come from (search, social media, messengers), time on site, exit pages… (e.g. Google Analytics, which uses cookies). Used for marketing |
- The **web ≠ the internet**. **Tim Berners-Lee** and colleagues at **CERN** (around 1989–91) created **HTML, HTTP and the first browser** (he won the Turing Award). He's often wrongly called "the inventor of the internet".

## 9. HTML `[60:02]`
- **HyperText Markup Language** describes **content and structure** using **tags**. The current version is **HTML5** (2008, now a living standard). Plain HTML is enough for a functional site, and **simpler pages are more accessible** (e.g. for screen readers).
- **Elements** use **tags in angle brackets**, usually as an opening/closing pair `<p>…</p>`. Tags are **case-insensitive**. Some are **self-closing** (`<br>`, `<img>`). **Indentation doesn't affect rendering**, so use it for readability. Browsers are **forgiving** of errors.
```html
<!DOCTYPE html>
<html>
  <head>
    <title>CS107 Page</title>                    <!-- shown in the browser tab -->
    <link rel="stylesheet" href="style.css">    <!-- external CSS -->
  </head>
  <body>
    <h1>Introduction</h1>                        <!-- h1 is the biggest, h2 smaller… -->
    <p>Hello to <b>all</b> the <i>students</i> <s>in class</s><br>new line</p>
    <a href="students.html">Students page</a>    <!-- a = anchor, href = hypertext reference -->
    <ul><li>item</li><li>item</li></ul>          <!-- unordered (bullets) -->
    <ol><li>item</li><li>item</li></ol>          <!-- ordered (numbered) -->
    <img src="coffee.jpg" alt="Bags of coffee beans and a cat in a box"
         title="My coffee haul">                  <!-- alt: screen readers / failed load; title: on hover -->
  </body>
</html>
```
- **Formatting tags:** `<b>` bold, `<i>` italic, `<u>` underline, `<s>` strikethrough, `<br>` line break.
- **Lists** are mostly used to build **navigation menus** (styled with CSS).
- **Attributes** are `name="value"` pairs inside a tag: `href`, `src`, `alt`, `title`, `style`… **Add `alt` text to meaningful images** for accessibility.
- **Inspect element** (right-click → Inspect) shows, and lets you **edit**, the **local copy** of the page. It doesn't change the server's version (sadly for schoolchildren with opinions about their teachers).

## 10. CSS `[81:00]`
- **Cascading Style Sheets** separate **presentation from content**: colours, size, position, fonts, borders, backgrounds, hover effects. The **browser combines** the HTML structure with the CSS.
```css
p    { color: #00A080; }   /* all <p> elements: RGB in hex */
body { color: #A0A0A0; }
```
- **Three places to put CSS**, from **weakest to strongest** (later overrides earlier: the "cascade"):
  1. **External file** linked with `<link rel="stylesheet" href="style.css">` (**the most common**)
  2. A **`<style>` block in `<head>`**
  3. **Inline** `style="color:#f00"` on a single element
- **DevTools** show which rules apply to an element and where they come from. You can try rules live (e.g. `display: none` hides an element. Ad-hiding extensions do exactly this).

## 11. Dynamic content `[89:00]`
| | Where it runs | Examples |
|---|---|---|
| **Client-side** | in **your browser**, after downloading | **JavaScript** changing elements via the **DOM** (Document Object Model, e.g. finding elements by ID) |
| **Server-side** | on the **server, before** it responds | **PHP** (the most common), **JSP** (Java). Often **queries a database** and **generates HTML** |

## 12. XML `[93:00]`
- The **eXtensible Markup Language** is a **meta-language**: you **define your own tags** to describe data's **meaning and structure** (e.g. `<books><book><title>…</title><author>…</author></book></books>`). HTML has a **fixed** tag set.
- XML gives a **tree hierarchy**. It's a common **data-dump format**, alongside **JSON** (similar purpose, more script-friendly) and **CSV** (flat, good for spreadsheets).
- A **DTD (Document Type Definition)** specifies the allowed elements and structure. The `<!DOCTYPE>` at the top of an HTML page comes from the same idea.
- **XSL (Extensible Stylesheet Language)** defines **transformations**, e.g. rendering the same XML for phone vs laptop, or exporting it to Word.

> [!note] Precision
> The lecture says "HTML is itself a form of XML". Strictly, HTML descends from **SGML**, like XML does. **XHTML** is the XML version of HTML. HTML5's `<!DOCTYPE html>` doesn't reference a full DTD.

## 13. Wrap-up `[97:08]`
This was the **last content lecture**. Friday: the **module wrap-up and exam info** lecture, plus a networks/web lab. Next Monday: the **final exam-prep session**. No lecture or lab on the final Friday.

## Quick self-test
1. What was the original motivation for networks? → **Sharing expensive resources (hardware and data).**
2. Client–server vs P2P? → **A central server answering clients vs resources and responsibilities spread across peers.**
3. Two reasons for a single gateway? → **A security boundary (firewall) and centralised address translation (NAT).**
4. What does a firewall filter on? → **Protocol/port, address, size, under an access control policy.**
5. What is packet switching? → **Data split into packets that travel by any route and are reassembled at the destination (Donald Davies).**
6. How many layers do OSI and TCP/IP have? → **7 and 4.**
7. TCP vs UDP? → **Reliable with a handshake and acknowledgements vs fast and unreliable (streaming).**
8. Ports for HTTP and SSH? → **80 and 22.**
9. What problem does NAT solve? → **IPv4 address exhaustion: many internal hosts share a few external IPs.**
10. What does DNS do, and why secure it? → **Maps hostnames to IPs. A compromised server can redirect users to malicious sites.**
11. What is the TLD of `cs.swansea.ac.uk`? → **.uk**
12. HTML vs CSS? → **Structure/content vs presentation/style.**
13. What is the CSS cascade order? → **External → `<style>` in the head → inline (the last wins).**
14. What does the `alt` attribute do? → **Provides alternative text for screen readers or if the image fails to load.**
15. Client-side vs server-side scripting? → **JavaScript in the browser (the DOM) vs PHP/JSP on the server before responding.**
16. How does XML differ from HTML? → **XML lets you define your own tags (a meta-language). HTML has a fixed set.**
