# IRONSPINE | When a routine AI update passes every test

**Completed on time Nov 26, 2026 · 23/23 flags · 2,250/2,250 points**  
**Guided second pass Dec 25, 2026 · LOG(N) Pacific Cyber Range**

**How did a routine update pass all six tests and still put customer information at risk?**

In this simulation, NovaBridge Analytics installed a compromised version of LiteLLM, the software that connects its application to AI services. When the live server began using more memory and processing power than usual, the team suspected repeated restarts.

Repeated restarts could explain the spike. What I wanted to understand was why the server also started an unexpected Python process and contacted an unfamiliar address.

## The Story So Far

![When a trusted AI update becomes a security risk. LiteLLM 1.82.8 passed six tests. A process tried to read cloud credentials. The live server showed suspicious activity 11 minutes 18 seconds after the package audit. Seven outbound connections and a customer export request did not prove data theft.](story.jpg)

**Were records taken?** The 235 database statements included one request to export customer records. The logs show neither what the database returned nor what crossed the network.

**What did the process records show?** The same unusual Python command appeared during testing and on the live server. The records don’t establish whether the Python startup file triggered it.

[Read the report · Leadership brief on page 1, IT findings on page 2](IRONSPINE.pdf) · [Review KQL, results and Defender screenshots](evidence.md)

## Why I went back after earning all 23 flags

A month after finishing IRONSPINE, I wanted to know how much I could still explain. I asked my AI coach to hold back my previous answers and ask me one question at a time. I relied on AI to write the KQL, explain unfamiliar commands and help me interpret results. My goal was to get better at deciding what to check next and explaining why.

### Microsoft Defender and KQL — Search filters and missing results

**I had 280 results and no idea where to start.** With help narrowing the search, I found the one pipeline entry that mentioned LiteLLM. Then I couldn’t find the upgrade in the package history. I’d left Defender set to the last 24 hours. When I changed it to 90 days, the upgrade appeared. That’s a troubleshooting step I’ll remember the next time a search comes back empty.

### Python startup and Base64 — The seven-minute gap

**Why did seven minutes pass before the suspicious Python process appeared?** I had the timestamp, but I couldn’t explain how a startup file worked or why we were searching for Base64. I asked to see what ran in between. Four other Python processes had started during that gap.

### Defender process trees — Cloud credentials and least privilege

Seeing Defender’s process tree helped. Process 3021 was a child of the test process and a parent to other processes. One of those tried to read cloud credentials. That brought me back to least privilege from Security+. Why would a software test need access to those keys? I still couldn’t tell whether Python had loaded that specific startup file.

### Network analysis — Comparing port 443 traffic across three days

**The quieter address caught my attention.** Both addresses showed Python traffic on port 443. I thought seven connections could easily blend in alongside 25 others. When I compared dates, the busier address appeared on all three days. The other appeared only on October 24, shortly after deployment.

### Encrypted traffic — What a successful connection proves

**I was too quick to draw a conclusion about encryption.** I initially took the fact that we couldn’t read the traffic as evidence it was malicious. What we actually knew was that the connections succeeded. Their contents were still unknown.

### PostgreSQL — `SELECT *`, row limits and `COPY` export requests

**I was new to PostgreSQL, too.** I started by asking about short sessions. What stood out as I read through the queries was what someone was asking for — up to 5,000 customer records, active API keys and a copy of the customer table. If my IT director asked me, “Did anyone get those records?” my answer would be, “I can show you the request. I’d need to see what the database returned and what left the network to answer that.”
