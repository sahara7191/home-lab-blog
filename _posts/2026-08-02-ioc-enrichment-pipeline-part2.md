---
title: "IOC Enrichment Pipeline (Part 2): URL and Domain Branches"
date: 2026-07-18
categories:
  - homelab
  - dfir
permalink: /homelab/ioc-enrichment-pipeline-part2/
tags:
  - n8n
  - dfir
  - threat-intel
  - virustotal
  - urlscan
  - otx
  - rdap
  - ollama
  - automation
  - soar
layout: single
author_profile: true
toc: true
toc_label: "On this page"
---
<br>

[Part 1](/home-lab-blog/homelab/ioc-enrichment-pipeline/) built an IOC enrichment pipeline that handles IPs and file hashes: paste an indicator, n8n queries threat intel sources, correlates them, and a local LLM writes a plain-language verdict. 

At this part, we are going to add to our workflow two more indicator types on the same pattern: URLs and domains. The design principle from Part 1 is still the same:  **the nodes gather data and decide the verdict; the model only writes it up.** Every branch computes CLEAN, SUSPICIOUS, or MALICIOUS with plain `if` statements before the model ever sees it.
<br>

## Workflow Overview

![IOC Workflow Part 2]({{ "/assets/images/IOC-Workflow-part2.png" | relative_url }})

<br>

## Prerequisites

- Two new API keys from sources:

| Source | Provides | Link |
| --- | --- | --- |
| Urlscan | Live sandbox render of a URL (screenshot, DOM) | [urlscan.io](https://urlscan.io) |
| OTX | Open Threat Intelligence Community | [otx.alienvault.com](https://otx.alienvault.com) |


- RDAP (Authoritative domain registration and age): [rdap.org](https://rdap.org) *(no key needed)* 

- VirusTotal API (from Part 1) is reused for both new branches.

<br>

## Step 1: Extend the Switch

Add two rules to the existing Switch. 

> **Order is IMPORTANT** because first match wins, and a URL contains a domain. The `url` rule must sit above `domain`. If your Switch currently has `ip` then `hash`, reorder to: `1. URL -> 2. IP -> 3. Domain -> 4. Hash` 

<br>

**<u>Routing Rule - URLs</u>** 

- **Value 1** (Expression): {% raw %}`{{ $json.ioc }}`{% endraw %}
- **Operator**: *String - matches regex*
- **Value 2** (Fixed): `^https?://`
- **Rename Output**: *ON* → `url`
<br>

**<u>Routing Rule - Domains</u>** *(place after IP, before hash)*

- **Value 1** (Expression): {% raw %}`{{ $json.ioc }}`{% endraw %}
- **Operator**: *String - matches regex*
- **Value 2** (Fixed): `^([a-z0-9-]+\.)+[a-z]{2,}$`
- **Rename Output**: *ON* → `domain`

Test all four routes before building anything downstream:

```
https://example.com/x                       -> url
8.8.8.8                                     -> ip
evil-domain.com                             -> domain
44d88612fea8a8f36de82e1278abb02f            -> hash
```
<br>

## Step 2: The Domain Branch

Three sources (HTTP-Request nodes) feed the domain branch, each answering a different question.

**<u>VirusTotal (VT-Domain)</u>**

- **Method**: `GET`
- **URL**: {% raw %}`https://www.virustotal.com/api/v3/domains/{{ $('Switch').item.json.ioc }}`{% endraw %}
- **Credential**: *Your API for VirusTotal*
<br>

**<u>OTX Domain</u>**

- **Method**: `GET`
- **URL**: {% raw %}`https://otx.alienvault.com/api/v1/indicators/domain/{{ $('Switch').item.json.ioc }}/general`{% endraw %}
- **Authentication**: *Generic Credential Type - Header Auth* (Name: `OTX-API`)

<br>

**<u>RDAP</u>**

- **Method**: `GET`
- **URL**: {% raw %}`https://rdap.org/domain/{{ $('Switch').item.json.ioc }}`{% endraw %}
- **Settings → On Error**: `Continue` 

> RDAP is the authoritative registry lookup. It tells you whether a domain is registered and when, which VirusTotal does not always have. It needs no key.

<br>

## Step 3: Correlate the Domain Results

Add a **Code** node after the three domain sources *(I named mine ***Domain merge***)*. This one is longer than the IP merge because getting the trust logic right took four separate fixes.

```javascript
const vt = $('VT-Domain').item.json.data.attributes;
const otx = $('OTX Domain').item.json;

// rdap.org sometimes returns the body as a JSON string in `data` rather than
// a parsed object. Handle both cases.
const rdapRaw = $('RDAP').item.json;
let rdap = {};
try {
  if (rdapRaw.data && typeof rdapRaw.data === 'string') {
    rdap = JSON.parse(rdapRaw.data);
  } else if (rdapRaw.data && typeof rdapRaw.data === 'object') {
    rdap = rdapRaw.data;
  } else {
    rdap = rdapRaw;
  }
} catch (e) {
  rdap = {};
}

// A registered domain returns real RDAP data with a name, handle, or events.
// Note: some TLDs (.edu, .gov, some ccTLDs) are not covered by rdap.org,
// so a false here does NOT by itself prove the domain is unregistered.
const isRegistered = !!(
  rdap &&
  !rdap.error &&
  (rdap.ldhName || rdap.handle || (rdap.events && rdap.events.length > 0))
);

// Domain age: prefer RDAP's registration event (authoritative), fall back to VT.
let domainAgeDays = null;
if (rdap.events && Array.isArray(rdap.events)) {
  const reg = rdap.events.find(e => e.eventAction === 'registration');
  if (reg && reg.eventDate) {
    domainAgeDays = Math.floor((Date.now() - new Date(reg.eventDate).getTime()) / 86400000);
  }
}
if (domainAgeDays === null && vt.creation_date) {
  domainAgeDays = Math.floor((Date.now() / 1000 - vt.creation_date) / 86400);
}

const summary = {
  ioc: $('Switch').item.json.ioc,
  type: 'domain',
  vtMalicious: vt.last_analysis_stats.malicious,
  vtSuspicious: vt.last_analysis_stats.suspicious,
  vtHarmless: vt.last_analysis_stats.harmless,
  vtReputation: vt.reputation,
  registrar: vt.registrar || 'unknown',
  domainAgeDays: domainAgeDays,
  isRegistered: isRegistered,
  otxPulseCount: (otx.pulse_info && otx.pulse_info.count) ? otx.pulse_info.count : 0
};

// Deterministic verdict.
// VirusTotal malicious = vendors directly flagging the domain (strong, can convict).
// OTX pulse count = appearances in threat reports (indirect; popular legit domains
// accumulate these too, so it can only raise suspicion, never convict alone).
let verdict = 'CLEAN';
if (summary.vtMalicious >= 5) {
  verdict = 'MALICIOUS';
} else if (summary.vtMalicious >= 1 || summary.otxPulseCount >= 20) {
  verdict = 'SUSPICIOUS';
}

// Trust-signal checks: escalate CLEAN to SUSPICIOUS only on POSITIVE evidence
// that the domain lacks a track record, not merely because one source lacked data.
let suspiciousReason = null;
if (verdict === 'CLEAN') {
  if (domainAgeDays !== null && domainAgeDays < 30) {
    verdict = 'SUSPICIOUS';
    suspiciousReason = `domain is newly registered (${domainAgeDays} days old)`;
  } else if (!isRegistered && domainAgeDays === null && summary.vtHarmless < 5) {
    verdict = 'SUSPICIOUS';
    suspiciousReason = 'no registration, age, or reputation data found in any source';
  }
}
summary.verdict = verdict;
summary.suspiciousReason = suspiciousReason;

const ageText = domainAgeDays !== null ? `${domainAgeDays} days` : 'unknown';
const regText = isRegistered ? 'registered' : 'unknown (not in RDAP)';

summary.prompt = `You are a SOC analyst. The verdict has already been determined: ${verdict}. Do not change it. Write a report in EXACTLY this format:

## Verdict: ${verdict}
- fact one
- fact two
- fact three

**Recommendation:** One short sentence.

Rules: line 1 must be exactly "## Verdict: ${verdict}". Use 4 to 6 bullets, each one fact under 15 words. The bullets must justify the ${verdict} verdict using the data below.${suspiciousReason ? ` Include a bullet noting that ${suspiciousReason}.` : ''} No paragraphs, no introduction, no text after the recommendation.

Threat intelligence data:
IOC (domain): ${summary.ioc}
Registration status: ${regText}
VirusTotal: ${summary.vtMalicious} malicious, ${summary.vtSuspicious} suspicious, ${summary.vtHarmless} harmless (reputation: ${summary.vtReputation})
OTX threat pulses: ${summary.otxPulseCount}
Registrar: ${summary.registrar}
Domain age: ${ageText}`;

return [{ json: summary }];
```

This code went through four fixes, each one a case that broke the previous version:

> **RDAP came back as a string, not an object.** `rdap.ldhName` was `undefined`, so `google.com` read as "not registered." rdap.org returned the whole response as a JSON string inside a `data` field. The `JSON.parse` with a try/catch handles it.

> **A missing registrar flagged Microsoft.** My first trust check treated `registrar === 'unknown'` as suspicious. VirusTotal simply had no registrar field for `microsoft.com`, so a legitimate domain got flagged. A missing field from one source is not evidence of anything. I removed that check.

> **.edu and .gov are not in RDAP.** `wgu.edu` failed the RDAP lookup and read as unregistered. The fix: when registration data is missing, fall back to VirusTotal's harmless count as a track-record signal. A domain with dozens of vendors calling it harmless stays CLEAN even without RDAP coverage.

> **OTX said Yandex was malicious.** `yandex.ru` had 50 OTX pulses and my naive threshold convicted it. But OTX pulse count measures how often a domain appears in threat *research*, and big legitimate services accumulate these because attackers abuse them. The fix encodes a real principle: a direct detection signal (VirusTotal) can convict; an indirect mention signal (OTX) can only raise suspicion.

<br>

Connect **Domain merge** node into the shared **Basic LLM Chain** from Part 1.
<br>

## Step 4: The URL Branch

URLs need VirusTotal's URL endpoint (which requires base64 encoding) plus urlscan.io for a live render. 

To this branch we are going to add six nodes:

**<u>VT URL encode</u>** (Code node) is a first in the branch. VirusTotal identifies URLs by their base64url encoding.

```javascript
const url = $('Switch').item.json.ioc;
// VirusTotal URL identifier: base64url without padding
const vtId = Buffer.from(url).toString('base64url');
return [{ json: { ioc: url, vtId: vtId } }];
```
<br>

**<u>VT-URL</u>** (HTTP Request)

- **Method**: `GET`
- **URL**: {% raw %}`https://www.virustotal.com/api/v3/urls/{{ $json.vtId }}`{% endraw %}
- **Credential**: *Your API for VirusTotal*
- **Settings → On Error**: `Continue` *(a never-scanned URL returns 404)*
<br>

**<u>Urlscan submit</u>** (HTTP Request)

- **Method**: `POST`
- **URL**: `https://urlscan.io/api/v1/scan/`
- **Authentication**: *Generic Credential Type - Header Auth* (Name: `urlscan API`)
- **Send Headers**: *ON* → `Content-Type` = `application/json`
- **Send Body**: *ON* → **Using JSON**: 

```json
{
  "url": "{{ $('VT URL encode').item.json.ioc }}",
  "visibility": "unlisted"
}
```

>  **Why *visibility: unlisted* ?** 
Urlscan defaults to public, and anyone can browse public submissions. Submitting a live phishing URL publicly tips off the attacker and can leak tokens embedded in the URL. Always unlisted for real investigation.

<br>

**<u>Wait</u>** - add a **Wait** node set to **30 seconds**. urlscan needs time to render the page before results are ready. 
<br>

**<u>Urlscan result</u>** (HTTP Request)

- **Method**: `GET`
- **URL**: {% raw %}`https://urlscan.io/api/v1/result/{{ $('Urlscan submit').item.json.uuid }}/`{% endraw %}
- **Authentication**: *the same urlscan Header Auth credential*
- **Settings → On Error**: `Continue`

<br>

## Step 5: Correlate the URL Results

Add a **Code** node named ***URL merge***. It guards against VirusTotal 404s (unscanned URLs) and captures the urlscan screenshot for display.

```javascript
// VT may 404 on unscanned URLs; guard for it
const vtItem = $('VT-URL').item.json;
const vt = (vtItem.data && vtItem.data.attributes) ? vtItem.data.attributes : null;

const scan = $('Urlscan result').item.json;
const verdicts = (scan && scan.verdicts && scan.verdicts.overall) ? scan.verdicts.overall : {};

const summary = {
  ioc: $('VT URL encode').item.json.ioc,
  type: 'url',
  vtMalicious: vt ? vt.last_analysis_stats.malicious : 0,
  vtSuspicious: vt ? vt.last_analysis_stats.suspicious : 0,
  vtHarmless: vt ? vt.last_analysis_stats.harmless : 0,
  urlscanScore: verdicts.score || 0,
  urlscanScreenshot: `https://urlscan.io/screenshots/${$('Urlscan submit').item.json.uuid}.png`,
  urlscanMalicious: verdicts.malicious || false,
  finalUrl: (scan && scan.page && scan.page.url) ? scan.page.url : summary_ioc_fallback(),
};

function summary_ioc_fallback() {
  return $('VT URL encode').item.json.ioc;
}

// Deterministic verdict
let verdict = 'CLEAN';
if (summary.vtMalicious >= 5 || summary.urlscanMalicious === true || summary.urlscanScore >= 5) {
  verdict = 'MALICIOUS';
} else if (summary.vtMalicious >= 1 || summary.urlscanScore >= 1) {
  verdict = 'SUSPICIOUS';
}
summary.verdict = verdict;

summary.prompt = `You are a SOC analyst. The verdict has already been determined: ${verdict}. Do not change it. Write a report in EXACTLY this format:

## Verdict: ${verdict}
- fact one
- fact two
- fact three

**Recommendation:** One short sentence.

Rules: line 1 must be exactly "## Verdict: ${verdict}". Use 4 to 6 bullets, each one fact under 15 words. The bullets must justify the ${verdict} verdict using the data below. No paragraphs, no introduction, no text after the recommendation.

Threat intelligence data:
IOC (URL): ${summary.ioc}
VirusTotal: ${summary.vtMalicious} malicious, ${summary.vtSuspicious} suspicious, ${summary.vtHarmless} harmless
urlscan.io score: ${summary.urlscanScore} (flagged malicious: ${summary.urlscanMalicious})
Final URL after redirects: ${summary.finalUrl}`;

return [{ json: summary }];
```

Connect **URL merge** into the shared **Basic LLM Chain** as well.

**Why VirusTotal and Urlscan complement each other:** I tested a malware download URL (`hxxp://178[.]16[.]54[.]200/.../OmOL3sk[.]exe`) from OTX that VirusTotal flagged with 24 detections but urlscan scored 0. A direct download link has no phishing *behaviour* to render, so urlscan shrugged, while VirusTotal's blocklist caught it. The reverse happens with a freshly built phishing page that no blocklist knows yet but Urlscan renders as a fake login form. Neither source alone is enough.

> **Why I left OTX off the URL branch.** I nearly added it, then tested `https://www.googletagmanager.com/gtag/js`, a legitimate Google script that also appears in OTX pulses because researchers document infrastructure that malware contacts. It is the same trap as Yandex on the domain branch: OTX measures attention, not malice. On the URL branch, VirusTotal and urlscan already cover both known-bad and behavioural detection, so OTX would add mostly noise. More sources is not always better; the right sources for each indicator type is what matters.

<br>

## Step 6: Show the Urlscan Screenshot

The URL branch has one extra treat: Urlscan captures a screenshot of the rendered page, and it can be displayed right under the verdict. Because the exact URL must survive, I build it in code rather than trusting the model to reproduce it.

Add a **Code** node after the **Basic LLM Chain** (connected to the **Markdown** node), named ***Format URL output***. It converts the model's markdown to HTML, colours the verdict heading, and appends the screenshot only for URL results.

```javascript
let text = $('Basic LLM Chain').item.json.text.trim();

// Determine verdict class from the heading
let cls = 'clean';
if (/verdict:\s*malicious/i.test(text)) cls = 'mal';
else if (/verdict:\s*suspicious/i.test(text)) cls = 'sus';

// Convert the model's markdown to HTML
let html = text
  .replace(/[ \t]+\n/g, '\n')
  .replace(/^##\s*(Verdict:.*)$/im, `<h2 class="${cls}">$1</h2>`)
  .replace(/^\-\s*(.*)$/gm, '<li>$1</li>')
  .replace(/(<li>.*<\/li>\n?)+/s, m => `<ul>${m}</ul>`)
  .replace(/\*\*Recommendation:\*\*\s*/i, '</ul><p class="rec"><strong>Recommendation:</strong> ')
  .replace(/\*\*(.+?)\*\*/g, '<strong>$1</strong>')
  .replace(/\n{2,}/g, '\n')
  .trim();

// Close the recommendation paragraph if it was opened
if (html.includes('<p class="rec">') && !html.trimEnd().endsWith('</p>')) {
  html += '</p>';
}

// Append urlscan screenshot (URL branch only)
let screenshotUrl = null;
try {
  screenshotUrl = $('URL merge').item.json.urlscanScreenshot || null;
} catch (e) {
  screenshotUrl = null;
}
if (screenshotUrl) {
  html += `<hr style="margin:20px 0;border:none;border-top:1px solid #ccc;"><p><strong>urlscan render:</strong></p><img src="${screenshotUrl}" style="max-width:100%;border-radius:8px;margin-top:8px;">`;
}

return [{ json: { text: html } }];
```

Point the **Complete Form** (Form Ending) node's text at this node by adding `{{ $('Format URL output').item.json.text }}`.

```
...
<div class="verdict-wrap">
  <p><strong>IOC:</strong> <code>{{ $('Switch').item.json.ioc }}</code></p>
  {{ $('Format URL output').item.json.text }}
</div>
```

<br>

## Testing


**The Domain Branch:**

`microsoft[.]com` 
- Verdict: 🟢 CLEAN
- Proof: Established, registered, no detections. Microsoft passing proves the missing-registrar false positive is gone.

![Domain test screenshots]({{ "/assets/images/microsoft.png" | relative_url }})

<br>

`wgu[.]edu`
- Verdict: 🟢 CLEAN
- Proof: Not covered by RDAP, but VirusTotal's harmless reputation carries it. The .edu gap is handled.

![Domain test screenshots]({{ "/assets/images/wgu.png" | relative_url }})

<br>

`yandex[.]ru`
- Verdict: 🟠 SUSPICIOUS
- Proof: 50 OTX pulses raise suspicion but do not convict, because VirusTotal has no direct detections.

![Domain test screenshots]({{ "/assets/images/yandex.png" | relative_url }})

<br>

`evil-domain[.]com`  *(just random name)*
- Verdict: 🟠 SUSPICIOUS
- Proof: No registration in RDAP, no age anywhere, no reputation. Genuinely unknown, so not safe to call clean.

![Domain test screenshots]({{ "/assets/images/evil-domain.png" | relative_url }})

<br>

`financesocks[.]xyz`
- Verdict: 🔴 MALICIOUS
- Proof: 11 VirusTotal detections convict directly. A young `.xyz` domain with no legitimate footprint.

![Domain test screenshots]({{ "/assets/images/financesocks.png" | relative_url }})

<br>


**The URL Branch:**

`hxxp://178[.]16[.]54[.]200/.../OmOL3sk[.]exe`
- Verdict: 🔴 MALICIOUS
- Proof: 24 VirusTotal detections. urlscan scored it 0, which is exactly why both sources exist.

![URL test with urlscan screenshot]({{ "/assets/images/OmOL3sk.png" | relative_url }})

<br>

`hxxps://www.googletagmanager[.]com/gtag/js`
- Verdict: 🟢 CLEAN
- Proof: Both sources agree, and urlscan's render shows the genuine Google copyright header. This is the test that convinced me to leave OTX off the URL branch.

![URL test with urlscan screenshot]({{ "/assets/images/googletagmanager.png" | relative_url }})

<br>

> Same rule as Part 1: do not trust the banner alone. After every test I opened the VirusTotal and urlscan pages in the browser and confirmed the numbers matched. 

<br>

## Conclusion

Part 1's lesson was that the *code*, not the model, should make the call. Part 2 added a second lesson that only showed up once I had more sources to reconcile: **not all signals mean the same thing, and adding more of them can make a tool worse, not better.**

A VirusTotal detection is a vendor directly flagging something as bad. An OTX pulse is a domain being *mentioned* in threat research, which happens to legitimate infrastructure all the time. Treating those two as equal is how you end up calling Yandex malicious. The fix was to let direct signals convict and indirect signals only raise suspicion, and to escalate on positive evidence of risk rather than on the mere absence of data.

Every one of the four domain-branch bugs came back to the same idea from a different angle: absence of a bad signal is not a good signal, a missing field is not a red flag, and popularity is not guilt. Encoding that judgment in plain `if` statements, where anyone can read and tune it, is the whole point.

Two indicator types down, and the pattern holds: a new Switch rule, the right sources, a merge node that decides in code, and the same model doing nothing but explaining. Next is the bigger jump, parsing a phishing `.eml` and feeding every indicator it contains through the branches built so far.

<br>

## What's Next

**Part 3: Phishing email triage.** Upload an `.eml` instead of typing an indicator, parse the sender IP, embedded links, and attachment hashes, then run each extracted IOC through the four branches this series has now built.

**The finale: a purple-team loop.** Atomic Red Team fires an ATT&CK technique, Wazuh detects it and generates an alert, n8n receives it via webhook, this pipeline enriches the IOCs in the alert, and the verdict lands in my notifications. Simulate, detect, enrich, respond.
