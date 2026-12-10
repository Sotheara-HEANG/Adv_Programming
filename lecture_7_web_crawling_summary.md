# Lecture 7: Web Crawling

**Course:** Information Web Retrieval and Analytics  
**Instructor:** DORN Dawin (Institut de Technologie du Cambodge)  
**Date:** December 1, 2026  

---

## 1. Introduction

* **Definition:** Web crawling is the process of gathering pages from the web in order to index them and support a search engine.
* **Objective:** To quickly and efficiently gather as many useful web pages as possible, along with the link structure that interconnects them.

---

## 2. Features of a Web Crawler

### Mandatory Features (Must Provide)
* **Robustness:** Must be resilient to crawler traps—both malicious traps and inadvertent traps caused by faulty website development.
* **Politeness:** Must respect both implicit and explicit web server policies that regulate the rate at which a crawler can visit them.

### Desirable Features (Should Provide)
* **Distributed:** Capable of executing across multiple machines.
* **Scalable:** Architecture should allow scaling up the crawl rate by adding more machines and bandwidth.
* **Performance & Efficiency:** Make efficient use of system resources (CPU, storage, and network bandwidth).
* **Quality:** Biased toward fetching "useful" pages first, as a large fraction of web pages have poor utility for user queries.
* **Freshness:** Operate in continuous mode to fetch updated copies of previously crawled pages, keeping the search index current.
* **Extensible:** Modular architecture to easily adapt to new data formats, fetch protocols, etc.

---

## 3. Basic Operation of a Hypertext Crawler

1. **Seed Set:** Begin with one or more initial URLs.
2. **Fetch:** Pick a URL from the seed set and download the corresponding web page.
3. **Parse:** Extract both the **text** and the **links (URLs)** from the fetched page.
4. **Index:** Feed the extracted text into a text indexer.
5. **URL Frontier:** Add the extracted links to the URL frontier (the queue of URLs whose pages have yet to be fetched).

---

## 4. Components of a Web Crawler Architecture

To sustain high download rates, large-scale web crawlers distribute the following five core components across multiple machines:

### 1. Domain Name Translation
* Translates a URL's host name into a 32-bit IP address.
* Standard DNS is often too slow for a crawler requiring thousands of translations per second.
* **Solution:** Maintain an internal **translation cache** that maps host names to IP addresses, expiring and refreshing entries as they become stale.

### 2. Robots Exclusion Protocol
* Verifies whether access to a page is permitted by the website before downloading.
* Permissions are retrieved by appending `/robots.txt` to the host name (e.g., `http://en.wikipedia.org/robots.txt`) and are cached locally.
* The file contains comments and directives such as `User-agent` and `Disallow`.

```text
# Example from robots.txt
User-agent: wget
Disallow: /

User-agent: *
Disallow: /wiki/Special:Random
Disallow: /wiki/Special:Search
```

### 3. Download
* Fetches the page via the **HTTP protocol** (supports formats like HTML, PDF, images, etc.).
* Must resolve **redirections** when content has moved elsewhere.
* **Challenge:** JavaScript-generated redirections are the most difficult to handle because determining the target URL may require executing the JavaScript.

### 4. Post-Processing
* **Archiving:** Stores downloaded pages in an archive for indexing. Older copies may be kept to estimate page change frequency/type and to serve as a fallback if a future download fails.
* **Respecting HTML Conventions:**
  * **Page-level:** `<meta name="robots" content="noindex">` instructs the crawler not to index the page.
  * **Link-level:** `<a href="..." rel="nofollow">` instructs the crawler to ignore the link.
* **Link Extraction:** Extracts valid URLs and sends them to the priority queue.

### 5. Priority Queue (URL Frontier)
* Stores URLs extracted during post-processing to determine the next pages to crawl.
* **Scale & Storage Challenge:** Assuming an average URL length of 64 bytes, a queue for 8 billion pages requires roughly **0.5 TB** of storage (uncompressed).
* Combined with the need to handle millions of updates per second, this scale limits how sophisticated the queue management strategies can be.