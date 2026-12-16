# CS2 Phishing & Scam Domains Blocklist

An open-source, community-verified blocklist of active Counter-Strike 2 phishing domains, fake Steam OpenID credential harvesters, Browser-in-the-Middle (BitB) traps, and skin marketplace clones.

Maintained by **[CS2Websites.com](https://cs2websites.com)** and powered by real-time heuristic scanning from our free **[CS2 Scam Site Checker](https://cs2websites.com/tools/scam-detector)**.

---

## What This Dataset Covers
- **Fake Steam OpenID Portals:** Pages rendering simulated Valve login prompts to harvest Steam Guard credentials.
- **Typosquatting & Marketplace Clones:** Addresses imitating CSFloat, Tradeit, CS.MONEY, and other popular CS2 platforms.
- **Tournament & Voting Scams:** Sites soliciting fake team votes or tournament registration to intercept Steam Web API keys.
- **Fake Giveaway Baits:** Malicious `.xyz`, `.top`, and `.ru` landing pages claiming to distribute free knives or balance codes.

---

## Formats Available
- **Structured JSON:** [`domains.json`](./domains.json) — Includes target domain, threat category, and risk rating.
- **Live Tool Verification:** Inspect any suspicious domain live using the [CS2 Scam Detector](https://cs2websites.com/tools/scam-detector).

---

## Usage in Discord Bots & Security Extensions

### Node.js / JavaScript
```javascript
const response = await fetch("https://raw.githubusercontent.com/TaczCS/cs2-phishing-domains-blocklist/main/domains.json");
const blocklist = await response.json();

function isBlocked(url) {
  const hostname = new URL(url).hostname.replace(/^www\./, "");
  return blocklist.some(item => item.domain === hostname);
}
```

### Python
```python
import requests

url = "https://raw.githubusercontent.com/TaczCS/cs2-phishing-domains-blocklist/main/domains.json"
data = requests.get(url).json()
blocked_domains = {item["domain"] for item in data}

def check_domain(domain):
    return domain.lower().replace("www.", "") in blocked_domains
```

---

## Reporting New Phishing Domains
Found an active phishing link or suspicious CS2 website?
1. Submit a scan via the **[CS2Websites Scam Detector](https://cs2websites.com/tools/scam-detector)** for automated sandbox analysis.
2. Open a Pull Request or Issue in this repository following the format in `domains.json`.

---

## License
Published under the [MIT License](./LICENSE). Free for integration into anti-scam Discord bots, browser extensions, and cybersecurity research.
