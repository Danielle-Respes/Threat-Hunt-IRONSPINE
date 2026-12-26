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

### Why I repeated the hunt and where I needed help

I’d already completed IRONSPINE. I came back to practice explaining my answers before looking at my earlier work. AI wrote the KQL and guided me with questions.

I found the timestamp, but I didn’t understand Python startup or why we filtered for Base64. I asked for a wider timeline. In Defender, I noticed that process 3021 was both a child and a parent. That helped me see which process started the attempt to read cloud credentials.
