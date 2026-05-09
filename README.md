# Recon Notes

> Recon is not about making noise.
> It is about seeing what others ignore.

---

# Passive Enumeration

## Subfinder

```bash
subfinder -d target.com
```

## Assetfinder

```bash
assetfinder --subs-only target.com
```

## Waybackurls

```bash
waybackurls target.com
```

## Gau

```bash
gau target.com
```

---

# DNS & Port Discovery

## DNSX

```bash
cat domains.txt | dnsx
```

## Naabu

```bash
naabu -host target.com
```

## Nmap

```bash
nmap -sV target.com
```

---

# Live Host Detection

## HTTPX

```bash
cat domains.txt | httpx
```

## Gowitness

```bash
gowitness scan file -f alive.txt
```

---

# Crawling & URL Collection

## Katana

```bash
katana -u https://target.com
```

## Hakrawler

```bash
hakrawler -url https://target.com
```

## Unfurl

```bash
cat urls.txt | unfurl domains
```

---

# Fuzzing & Parameter Discovery

## FFUF

```bash
ffuf -u https://target.com/FUZZ -w wordlist.txt
```

## GF Patterns

```bash
cat urls.txt | gf xss
```

## QSReplace

```bash
cat urls.txt | qsreplace "FUZZ"
```

---

# Vulnerability Scanning

## Nuclei

```bash
nuclei -u https://target.com
```

## Dalfox

```bash
dalfox url https://target.com/?q=test
```

---

# Notifications

## Notify

```bash
subfinder -d target.com | notify
```

---

# Workflow

```bash
subfinder → httpx → katana → gf → nuclei
```

---

# Notes

* Keep noise low.
* Verify findings manually.
* Automation helps, observation wins.
