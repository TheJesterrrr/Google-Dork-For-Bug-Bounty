# 🔍 Bug Bounty Program Discovery — Google Dork List

> These dorks are designed to find **self-hosted / direct bug bounty programs** that are not listed on major platforms, reducing competition from other hunters.

---

## 📌 Table of Contents
- [Self-Hosted / Direct Program](#self-hosted--direct-program)
- [Fintech / Startup](#fintech--startup-low-competition)
- [Security.txt Discovery](#securitytxt-discovery)
- [Indonesian Local Targets](#indonesian-local-targets)
- [Policy Page Discovery](#policy-page-discovery)
- [Usage Tips](#usage-tips)

---

## Self-Hosted / Direct Program

Programs not listed on HackerOne or Bugcrowd — typically less competition from other hunters.

```
site:*.com "responsible disclosure" "submit a report" -site:hackerone.com -site:bugcrowd.com
```
```
site:*.com "bug bounty program" "hall of fame" -site:hackerone.com
```
```
site:*.com inurl:security "we pay" "vulnerability"
```
```
site:*.com "security.txt" "bug bounty"
```
```
site:*.com inurl:/security "report a vulnerability" "reward"
```

---

## Fintech / Startup (Low Competition)

Fintech and startup targets tend to have lesser-known programs with fewer active hunters.

```
site:*.com "bug bounty" "fintech" OR "payment" "responsible disclosure"
```
```
site:*.io "security researcher" "report vulnerability" "reward"
```
```
site:*.co "hall of fame" "security" "responsible disclosure"
```

---

## Security.txt Discovery

`security.txt` is an RFC 9116 standard that companies use to officially publish their vulnerability disclosure policy.

```
site:*.com inurl:"/.well-known/security.txt" "bounty"
```
```
site:*.id inurl:"/.well-known/security.txt"
```
```
site:*.co.id "responsible disclosure" "security researcher"
```

---

## Indonesian Local Targets

Programs from Indonesian companies tend to have significantly fewer hunters compared to global programs.

```
site:*.co.id "program bug bounty" OR "responsible disclosure"
```
```
site:*.id "hall of fame" "keamanan" OR "security"
```
```
site:*.co.id inurl:security "laporkan kerentanan"
```

---

## Policy Page Discovery

Directly search for disclosure policy pages via URL patterns.

```
inurl:"/security-policy" "bug bounty" "reward"
```
```
inurl:"/vulnerability-disclosure" "eligible" "reward"
```
```
inurl:"/responsible-disclosure" "reward" -site:hackerone.com -site:bugcrowd.com
```

---

## Usage Tips

| Tip | Description |
|-----|-------------|
| `after:2024` | Append to any dork to filter for currently active programs |
| TLDs `.co.id`, `.id`, `.asia` | Tend to have fewer hunters compared to global `.com` targets |
| Manual `security.txt` check | Visit `target.com/.well-known/security.txt` after finding a target |
| Read scope first | Ensure the asset you want to test is within scope before starting recon |
| Verify program is active | Check the disclosure page's last updated date or contact the security team |

---

## ⚠️ Disclaimer

These dorks are intended solely for **finding legitimate bug bounty programs**. Always read and comply with a program's scope before conducting any testing. Testing outside of an authorized scope without permission is illegal.

---

*Last updated: June 2026*
