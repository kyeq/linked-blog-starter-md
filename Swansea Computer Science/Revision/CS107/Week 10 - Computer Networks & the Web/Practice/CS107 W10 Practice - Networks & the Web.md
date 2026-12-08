---
module: CS107
week: 10
type: practice
sources: [Worksheet 10 – Computer Networks and the Web]
tags: [CS107, CS107/week10, practice]
---

# W10 Practice · Networks and the Web

Based on **Worksheet 10**.
Notes: [[L28-29 Computer Networks & the Web]] · [[L30 Exam Prep & Revision]]

> [!info] Official solutions
> The Worksheet 10 solutions unlock on Canvas on **10 December 2026**. These answers are worked from the lecture slides. Compare them with the official sheet once it opens.

## 10.1 Pop quiz – match the terms
Terms: packet, network protocol, file server, wide‑area network, modem, router, ping, web server.

> [!question]- Match each term to its description.
> - **Packet** → unit of data communication across a network
> - **Network protocol** → rules for how data is formatted/processed on the network
> - **File server** → node dedicated to storage and management of files
> - **Wide‑area network** → collection of LANs connected across a large geographic range
> - **Modem** → converts data into a signal to pass along communication channels
> - **Router** → device that directs packets around a network
> - **Ping** → tests whether a particular node is reachable
> - **Web server** → node dedicated to responding to web page requests

## 10.2 Domain names
> [!question]- For `mikesdesktoppc.swansea.ac.uk`, give the top‑level domain, hostname and domain name.
> - **Top‑level domain:** `.uk`
> - **Hostname:** `mikesdesktoppc`
> - **Domain name:** `swansea.ac.uk` (Swansea registered under the UK academic domain `.ac.uk`)

## 10.3 HTML tags
> [!question]- Match each tag: `<html>`, `<p>`, `<body>`, `<script>`, `<h1>`, `<h6>`, `<ul>`, `<ol>`, `<img>`.
> - `<html>` → the **root** of the document
> - `<p>` → a separate **paragraph**
> - `<body>` → container for the **main content**
> - `<script>` → a block of **JavaScript**
> - `<h1>` → **top‑level** heading
> - `<h6>` → **bottom‑level** heading
> - `<ul>` → **unordered** list
> - `<ol>` → **ordered** list
> - `<img>` → an **image**

## Extra practice
> [!question]- E1. Which TCP/IP layer does each belong to: HTTP, TCP, IP, Ethernet/Wi‑Fi?
> HTTP → **Application** · TCP → **Transport** · IP → **Internet** · Ethernet/Wi‑Fi → **Network Interface**

> [!question]- E2. Is `192.168.0.300` a valid IPv4 address? Why?
> **No**. Each part is one byte, so it must be 0–255.

> [!question]- E3. How many bits are in an IPv6 address, and how many hex digits are in each group?
> **128 bits**, 8 groups of 16 bits, so **4 hex digits** per group.

> [!question]- E4. Write HTML for a link to `https://www.swansea.ac.uk` with the text "Swansea Uni", and a red paragraph using an inline style.
> ```html
> <a href="https://www.swansea.ac.uk">Swansea Uni</a>
> <p style="color:#FF0000">This is red</p>
> ```

> [!question]- E5. Write a script that changes the text of `<p id="msg">` to "Done!".
> ```html
> <script>
>   document.getElementById("msg").innerHTML = "Done!";
> </script>
> ```

> [!question]- E6. Give two benefits of a gateway with a firewall for a university network.
> All outside traffic passes one point, so it can be **filtered** by an access control policy (block unwanted ports or sites) and **monitored** in one place.

## Challenge
> [!tip] CatsRUs.zip
> Canvas has `CatsRUs.zip` (HTML5 pages, a CSS file and images). Open the pages in a browser, change the CSS and watch the whole site update. Then build a small page of your own.
