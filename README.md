# IRONSPINE | When a routine AI update passes every test

**Completed on time Nov 26, 2026 · 23/23 flags · 2,250/2,250 points**  
**Guided second pass Dec 25, 2026 · LOG(N) Pacific Cyber Range**

**How did a routine update pass all six tests and still put customer information at risk?**

In this simulation, NovaBridge Analytics installed a compromised version of LiteLLM, the software that connects its application to AI services. When the live server began using more memory and processing power than usual, the team suspected repeated restarts.

I followed the update from testing to the live server to find out what else could explain the spike, which accounts might be at risk and whether customer records left the company.

## The Story So Far

![When a trusted AI update becomes a security risk. LiteLLM 1.82.8 passed six tests. A process tried to read cloud credentials. The live server showed suspicious activity 11 minutes 18 seconds after the package audit. Seven outbound connections and a customer export request did not prove data theft.](story.jpg)

**Were records taken?** I found one request to export customer records among 235 database statements. The logs show neither what the database returned nor what crossed the network.

**What made me question the restart explanation?** I found the same unusual Python command during testing and on the live server. During testing, a process it launched tried to read a file containing cloud account credentials.

[Read the report · Leadership brief on page 1, IT findings on page 2](IRONSPINE.pdf) · [Review KQL, results and Defender screenshots](evidence.md)

### What I learned on the second pass

I first wondered if someone had slipped a new job into the weekly update. I checked the package history, corrected my Defender time filter and widened the timeline to see what launched Python. AI wrote the KQL and coached me through Python startup. I could trace the parent and child processes, but I couldn’t prove which startup file triggered them.
