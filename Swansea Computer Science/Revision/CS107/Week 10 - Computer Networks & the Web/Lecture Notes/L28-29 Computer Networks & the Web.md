---
module: CS107
week: 10
lecture: 28-29
title: Computer Networks; Building Web Pages
sources: [Lecture 28-29 slides (Canvas), Worksheet 10 (Canvas)]
tags: [CS107, CS107/week10, networks, tcp-ip, dns, html, css, xml, revision]
---

# L28-29 · Computer Networks; Building Web Pages

> [!summary] In one minute
> A **network** is computing devices (**nodes**) connected, by wire or wireless, to communicate and share resources. Networks are **LAN / MAN / WAN** and laid out as **ring, star or bus** topologies. A **gateway** joins a LAN to other networks, and a **firewall** filters traffic using an **access control policy**. Data travels by **packet switching**: split into numbered packets, each **routed** separately by **routers**, then reassembled. **Protocols** are the agreed rules: the **OSI model** (7 layers, conceptual) and **TCP/IP** (4 layers, real). **TCP** splits, orders and reliably delivers packets (with a **handshake**). **IP** routes them. **UDP** is faster but unreliable. **SMTP, FTP, Telnet, HTTP** sit on top. Devices have **IP addresses** (IPv4 32‑bit, IPv6 128‑bit), and **DNS** turns hostnames into IP addresses. On the **web**, browsers request pages from **web servers** using **URLs**. **HTML** describes **content** with tags, **CSS** describes **style** (external → head → inline, later wins), and **XML** describes **meaning** (a metalanguage, with a DTD and XSL).

**Module:** [[CS107 Overview]] · **Prev:** [[L27 Mergesort & Quicksort]] · **Next:** [[L30 Exam Prep & Revision]] · **Practice:** [[CS107 W10 Practice - Networks & the Web]]

---

## Part A · Computer networks (L28)

### 1. Basics
| Term | Meaning |
|---|---|
| **Network** | Computing devices connected to communicate and share resources |
| **Node** | A device on the network |
| **Protocol** | Rules defining how data is formatted and processed on a network |
| **File server** | A computer dedicated to storing and managing files for network users |
| **Client‑server** | A central node (server) responds to requests from other nodes (clients) |
| **P2P (peer‑to‑peer)** | Decentralised: resources and responsibilities shared among peers |

### 2. Network sizes and topologies
- **LAN (local‑area):** a small number of machines in a close geographical area.
- **WAN (wide‑area):** connects LANs over large distances.
- **MAN (metropolitan‑area):** infrastructure in and around large cities.

| Topology | Layout | Weak point |
|---|---|---|
| **Ring** | Closed loop, messages travel **one direction** | One broken link can stop the ring |
| **Star** | All nodes connect to **one central node**, which carries every message | Central node fails → whole network fails |
| **Bus** | All nodes share **one line**, messages travel **both directions** | The shared line is a single point of failure, and traffic collides |

### 3. Joining networks
- **Gateway:** one node handles all communication between its LAN and other networks. One place to manage, secure and monitor traffic.
- **Firewall:** a gateway machine and its software that **filters traffic**, following an **access control policy** (the organisation's rules about what communication is allowed).
- **Internet:** a WAN spanning the planet. The **Internet backbone** is the set of high‑speed networks run by large companies (e.g. BT, AT&T). An **ISP** provides access to the Internet.

### 4. Types of connection
| Connection | How |
|---|---|
| **Phone modem** | Converts data to an **analog audio signal** over a phone line and back |
| **DSL** | Digital data over ordinary **copper phone lines** |
| **Broadband** | Faster than about **768 kbps**. Fibre, coaxial or twisted pair |
| **Fibre** | **Pulses of light** in fibre‑optic cable instead of electricity. Much faster |

Download and upload speeds often differ, because most users download far more than they upload, so providers give more capacity to downloads.

### 5. Packet switching
- **Packet:** a unit of data sent across a network.
- **Router:** directs a packet between networks towards its destination.
- **Packet switching:** split a message into **fixed‑size, numbered packets**. Each is **routed individually** (possibly by different paths, around bottlenecks) and **reassembled** at the destination. If one packet is corrupted, only that one is resent.

### 6. Protocols: OSI and TCP/IP
- Early protocols were **proprietary**. The **OSI Reference Model** is a **7‑layer logical** breakdown so devices from different vendors can communicate. Layers, top to bottom: Application, Presentation, Session, Transport, Network, Data Link, Physical.
- The **TCP/IP model** follows OSI's ideas with real implementations, in **4 layers**: **Application, Transport, Internet, Network Interface**.
- Protocols are layered, each relying on the one below: a **protocol stack**.

| Protocol / tool | Job |
|---|---|
| **TCP** (Transmission Control Protocol) | Breaks messages into packets, hands them to IP, then **orders and reassembles** them. Sets up a connection with a **handshake** first, resends corrupted packets and does error detection. **Reliable but slower** |
| **IP** (Internet Protocol) | **Routes** packets through the interconnected networks |
| **UDP** (User Datagram Protocol) | Like TCP but **no confirmation** of receipt. **Faster, less reliable** (good for streaming and games) |
| **Ping** | Tests whether a computer is **active and reachable** |
| **Traceroute** | Shows the **route** a packet takes |
| **SMTP** | Sends **email** |
| **FTP** | Transfers **files** |
| **Telnet** | Logs on to one computer from another |
| **HTTP** | Exchanges **web documents** |

High‑level protocols are tied to standard **port numbers** (e.g. HTTP 80, HTTPS 443, SMTP 25, FTP 21, Telnet 23).

### 7. Network addresses
- **Hostname:** words separated by dots that identify a computer (e.g. `boblaptop.swansea.ac.uk`).
- **IP address:** a numeric address identifying a device.
  - **IPv4:** **32 bits** as 4 one‑byte decimal numbers, e.g. `137.44.60.170`. The first three numbers are the **network ID** and the last is the **device ID** in the course's simple model.
  - **IPv6:** **128 bits** as 8 groups of 16 bits in **hex**, separated by colons, e.g. `2a03:2880:f158:181:face:b00c:0:25de`.
  - Both run **in parallel**.
- **Public vs local (private):** your ISP gives your public address. Your router assigns local addresses inside your network.
- **Static vs dynamic:** static never changes. Dynamic can change, which suits devices that join and leave often.

### 8. DNS
- **DNS (Domain Name System):** a distributed system for **hostname resolution**.
- **Domain name server:** translates a hostname into an IP address.
- **Domain squatting:** registering domain names to ransom them.

> [!example] `boblaptop.swansea.ac.uk`
> - **Host name:** `boblaptop` (the device)
> - **Domain name:** `swansea.ac.uk` (`swansea` is registered under the UK academic domain `.ac.uk`)
> - **Top‑level domain:** `.uk` (only the root of the internet is higher)

### 9. The World Wide Web
- **The Web:** the infrastructure of information plus the software used to access it. It is not the same as the Internet (the network underneath).
- **Web page:** a document containing or referencing data. **Link:** a connection between pages. **Website:** related pages joined by links.
- **URL:** hostname + `/` + path to a file, e.g. `boblaptop.swansea.ac.uk/a_file.txt`.
- **Web browser:** retrieves and displays pages. **Web server:** responds to page requests.
- "Visiting a website" is misleading: you don't go anywhere, the page is **copied to your computer**.
- **Search engines** rank pages using links between pages (Google's **PageRank** weighs the quality and quantity of links pointing to a page).
- **Cookies:** small text files a server stores on your computer about your visit. Used to count unique visitors, customise future visits and keep shopping carts. Not dangerous on their own.
- **Web analytics** (e.g. Google Analytics): where users are, which site referred them, which pages they visit, how long they stay and where they leave.

---

## Part B · Building web pages (L29)

### 10. HTML
- **HTML:** the language used to build web pages. A **markup language** uses **tags** to annotate information.
- **HTML5** was first released around 2008 and is now a "living standard". All major browsers support it.
- **Elements** are marked with tags in angle brackets: start tag `<body>`, end tag `</body>`, content in between.

```html
<!DOCTYPE html>
<html>
  <head>
    <title>My page</title>
  </head>
  <body>
    <h1>Hello</h1>
    <p>A paragraph with a <a href="other.html">link</a>.</p>
    <img src="cat.jpg" alt="A cat">
  </body>
</html>
```

| Element | Meaning |
|---|---|
| `<!DOCTYPE html>` | Tells the browser to follow the HTML standard |
| `<html>` | Root of the document |
| `<head>` | Information about the document (title, metadata) |
| `<body>` | Main content to display |
| `<p>` | Paragraph |
| `<a href="…">` | Hyperlink |
| `<b>` `<i>` `<u>` `<s>` | Bold, italic, underline, strikethrough |
| `<br />` | Line break |
| `<h1>` … `<h6>` | Headings. **h1 is the largest/top level**, h6 the smallest |
| `<ol>` / `<ul>` + `<li>` | Ordered / unordered list and its items |
| `<img src="…">` | Image. **No closing tag** |
| `<script>` | JavaScript code |

- **Attributes** give extra information as `name=value` pairs inside the start tag: `src`, `href`, `alt`, `style="text-align:center"`.

### 11. Content vs style
- **HTML** says what the content **is** (paragraph, image, list).
- **CSS (Cascading Style Sheets)** says how it **looks** (alignment, font, colour, borders, background).
- Keeping them separate means you can restyle a whole site by changing one file, and the content stays clean.
- **The browser** combines HTML and CSS, **ignores** extra spaces and blank lines in the HTML, and reflows the content to fit the window size.

### 12. CSS levels (the cascade)
1. **External file**, linked with `<link>`: `p {color:#FF0000}`
2. **In the head**: `<style type="text/css"> p {color:#00FF00} </style>`
3. **Inline** on one element: `<p style="color:#FF0000">This is red</p>`

They are applied in that order, and a **later (more local) style overrides** an earlier one.

### 13. Dynamic pages
| | Client‑side | Server‑side |
|---|---|---|
| When | **After** the page reaches you | **Before** the page is sent |
| Where it runs | Your browser | The web server |
| Example | **JavaScript** in `<script>` | **JSP** scriptlets in `<% … %>` |
| Good for | Interactivity | Personalisation, working with a **database** |

```html
<p id="test">This will be changed by the script.</p>
<script>
  document.getElementById("test").innerHTML = "Hello World!";
</script>
```

### 14. XML
- **XML (Extensible Markup Language):** describes a document's **meaning**, while HTML describes its **structure/display**.
- It is a **metalanguage** (a language for defining other languages). You choose your own tags.
- An XML document forms a **tree** (e.g. `students` → `student` → `name`, `age`, `major`, `results`).
- A **DTD (Document Type Definition)** lists which elements and attributes a document may use.
- **XSL (Extensible Stylesheet Language)** defines how to **transform** XML into other output formats.

```xml
<students>
  <student id="100026">
    <name>Joe</name><age>21</age><major>Biology</major>
  </student>
</students>
```

---

## ⚠️ Common mistakes
- **TCP** handles splitting, ordering and reliability. **IP** handles routing. Don't swap them.
- The **Internet** is the network. The **Web** is one service running on it.
- IPv4 is **32 bits** (4 × 8), IPv6 is **128 bits** (8 × 16, hex).
- In `name.swansea.ac.uk` the **TLD is `.uk`**, not `.ac.uk`.
- `<h1>` is the **biggest** heading, not the smallest.
- Colours and sizes belong in **CSS**, not HTML.
- Client‑side code runs **in the browser after delivery**. Server‑side runs **before** the page is sent.

## 🔗 Related
- [[L24 Errors, Complexity & Computability]] for parity and error detection on transmissions.
- [[L19-20 Introduction to Shell; Working with Files]] for `ssh`, `ftp` and other network commands.
- [[CS107 W10 Practice - Networks & the Web]]

---

## 🃏 Flashcards
#flashcards/CS107/networks-web

Computer network?::Computing devices (nodes) connected to communicate and share resources
Client‑server vs P2P?::A central server answers requests vs resources shared among equal peers
LAN, WAN, MAN?::Local small area / LANs joined over large distances / city‑wide
Ring, star, bus topology?::Closed one‑way loop / all through one central node / one shared two‑way line
Gateway?::A node that handles all communication between its LAN and other networks
Firewall?::A gateway and its software that filters traffic using an access control policy
ISP?::An organisation that provides Internet access
Packet switching?::Split messages into numbered packets, route each separately, reassemble at the destination
Router?::Device that directs packets between networks towards their destination
OSI model?::7‑layer conceptual model of network communication
TCP/IP model layers?::Application, Transport, Internet, Network Interface
TCP's job?::Splits messages into packets, orders and reassembles them, reliable delivery with a handshake
IP's job?::Routing packets to their destination
UDP vs TCP?::UDP is faster but doesn't confirm receipt (less reliable)
Ping vs traceroute?::Ping tests reachability; traceroute shows the route a packet takes
SMTP, FTP, Telnet, HTTP?::Email / file transfer / remote login / web documents
IPv4 vs IPv6 size and format?::32 bits as 4 decimal bytes vs 128 bits as 8 hex groups of 16 bits
Static vs dynamic IP?::Static never changes; dynamic can change
What does DNS do?::Translates hostnames into IP addresses
TLD, domain and host in mikesdesktoppc.swansea.ac.uk?::TLD .uk; domain swansea.ac.uk; host mikesdesktoppc
Web browser vs web server?::Browser retrieves and displays pages; server responds to page requests
Cookie?::Small text file a server stores on your computer about your visit
HTML vs CSS?::HTML = content/structure; CSS = how it looks
CSS cascade order?::External file, then head <style>, then inline; later overrides earlier
Which tag has no closing tag: <p>, <img>, <ul>?::<img>
Client‑side vs server‑side dynamic content?::Client‑side changes the page in the browser after delivery (JavaScript); server‑side builds it before sending (JSP)
XML vs HTML?::XML describes meaning; HTML describes structure/display
What is a DTD?::A definition of the elements and attributes an XML document may use
What is XSL?::A language for transforming XML into other formats

---

## ✍️ Self‑test
> [!question]- Q1. Why split messages into packets instead of sending one big block?
> If an error happens only the bad packet is resent, packets can take different routes around congestion, and the network can be shared between many users.

> [!question]- Q2. Compare TCP and UDP and give a use for each.
> TCP is reliable (handshake, ordering, resends) but slower: web pages, email. UDP is fast with no confirmation: video calls, online games, live streaming.

> [!question]- Q3. What are the hostname, domain name and TLD of `labpc7.cs.swansea.ac.uk`?
> Hostname **labpc7**, domain **cs.swansea.ac.uk**, TLD **.uk**.

> [!question]- Q4. Which topology fails completely if one node fails, and which node?
> **Star**, if the **central** node fails.

> [!question]- Q5. Write a minimal HTML5 page with a title "Revision", a top heading and an unordered list of two items.
> ```html
> <!DOCTYPE html>
> <html>
>   <head><title>Revision</title></head>
>   <body>
>     <h1>Revision</h1>
>     <ul><li>CS107</li><li>CS117</li></ul>
>   </body>
> </html>
> ```

> [!question]- Q6. An external CSS file makes paragraphs blue, the head `<style>` makes them green, and one paragraph has `style="color:red"`. What colour is each paragraph?
> That one paragraph is **red**. All others are **green**, because the head style overrides the external file.

> [!question]- Q7. Why is "visiting a website" a misleading phrase?
> You don't go anywhere. Your browser requests the page and the server sends a copy to your computer.

> [!question]- Q8. When would you use server‑side rather than client‑side dynamic content?
> When the page depends on data held on the server, such as a database (account pages, search results), or the logic must be hidden from the user.
