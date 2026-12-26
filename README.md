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

**[Final Hunt Report](IRONSPINE.pdf)** · [KQL, results and Defender screenshots](evidence.md)  
Executive summary · p. 1 &nbsp; | &nbsp; Investigation and recommendations · pp. 2–5 &nbsp; | &nbsp; Evidence · pp. 6–10

## Why I went back after earning all 23 flags

A month after finishing IRONSPINE, I wanted to know how much I could still explain. I asked my AI coach to hold back my previous answers and ask me one question at a time. I relied on AI to write the KQL, explain unfamiliar commands and help me interpret results. My goal was to get better at deciding what to check next and explaining why.

### What I did well

![Defender: changing the filter from 24 hours to 90 days revealed the upgrade. Python: four earlier processes ran during a 7 minute 24 second gap. Network: one address had 2, 14 and 9 connections across three days. The other had 0, 0 and 7.](investigation.png)

#### How I used outside research

A colleague questioned whether NovaBridge was affected. I checked two details against public research.

| Question | What I found |
| --- | --- |
| **Was our version affected?** | [Cloud Security Alliance](https://labs.cloudsecurityalliance.org/research/csa-research-note-teampcp-cicd-supply-chain-20260325-csa-sty/) listed `1.82.8` as compromised. [NovaBridge’s package audit](evidence.md) showed the upgrade from `1.82.6` to that exact version. |
| **Why did the startup file matter?** | [Semgrep](https://semgrep.dev/blog/2026/the-teampcp-credential-infostealer-chain-attack-reaches-pythons-litellm/) described the same file I saw in the logs, `litellm_init.pth`. It could run code when Python started, even if a test never used LiteLLM directly. |

### What I learned along the way

<details>
<summary><strong>Microsoft Defender &amp; KQL</strong> — Why was the upgrade missing from my search?</summary>

I had 280 pipeline records and no idea where to start. With help narrowing the search, I found the one entry that mentioned LiteLLM. Then I couldn’t find the upgrade in the package history.

I’d left Defender set to the last 24 hours. When I changed it to 90 days, the record appeared. **Next time a search comes back empty, I’ll check the date range first.**

</details>

<details>
<summary><strong>Python &amp; Base64</strong> — Why did seven minutes pass after the upgrade?</summary>

I was new to Python. I wanted to know why the suspicious process didn’t start as soon as the update installed the file. I asked to see what ran in between. Four other Python processes had already started.

With AI coaching, I learned that installing a file and running its instructions can happen at different times. I still couldn’t tell which processes loaded that file.

I also asked why we were searching for Base64. AI helped me read the command in two parts.

| Python function | What it does |
| --- | --- |
| `b64decode` | Turns encoded text back into bytes. |
| `exec` | Runs the result as Python code. |

The sample in the log decoded to just three dots (`...`). I could explain the command, but the sample didn’t reveal the full code.

</details>

<details>
<summary><strong>Defender process trees</strong> — Why would a software test need cloud keys?</summary>

Seeing the process tree helped me understand how one process could be both a child and a parent.

| Process ID | What I saw in Defender |
| --- | --- |
| `3020` | The test started another Python process. |
| `3021` | That Python process launched six more processes. |
| `3024` | One of them tried to read the AWS credentials file. |

That brought me back to **least privilege** from Security+. What access did the test actually need? The command showed an attempt. I couldn’t tell whether it returned any keys.

[See the test and its child process](tests.webp) · [See the attempted credential read](access.webp)

</details>

<details>
<summary><strong>Network analysis</strong> — Why did seven connections catch my attention more than 25?</summary>

Both addresses showed Python traffic on port 443. I thought seven connections could easily blend in alongside 25 others. I compared three days of activity.

- `52.25.130.122` appeared on October 22, 23 and 24.
- `198.51.100.44` appeared only on October 24, shortly after deployment.

The timing gave me a reason to look closer at the quieter address.

</details>

<details>
<summary><strong>Encrypted traffic</strong> — What did I get wrong about the connections?</summary>

I was too quick to assume that because we couldn’t read the traffic, it must be malicious. I went back to the Cloud Security Alliance report to check how the attackers used encryption.

The report helped me understand the technique. Our network logs could confirm seven successful connections, but they couldn’t tell me what went over them.

</details>

<details>
<summary><strong>PostgreSQL</strong> — What did <code>SELECT *</code>, <code>LIMIT</code> and <code>COPY</code> tell me?</summary>

I was new to PostgreSQL, too. I started by asking about short sessions. As I read the queries, what stood out was the information someone was asking for.

| SQL I reviewed | What the request was asking for |
| --- | --- |
| `SELECT * FROM customers LIMIT 5000` | All columns for up to 5,000 customers. |
| `SELECT * FROM api_keys WHERE revoked = false` | API keys that hadn’t been revoked. |
| `COPY (SELECT * FROM customers) TO STDOUT WITH CSV` | A CSV copy of the customer table. |

</details>

> **Could I tell my IT director that someone took the records?**  
> I could show the request. I’d need evidence of what the database returned and what left the network before I could say the records were taken.
