# IRONSPINE | When a routine AI update passes every test

**Completed on time Nov 26, 2026 · 23/23 flags · 2,250/2,250 points**  
**Guided second pass Dec 25, 2026 · LOG(N) Pacific Cyber Range**

NovaBridge Analytics (novabridge.io), a mid-size data analytics company in this simulation, installed a compromised version of LiteLLM during a weekly update. LiteLLM connects its application to AI services. All six tests passed. A minute after deployment, the live application server showed the same unusual Python command as the build server.

## The Story So Far

![A bug hides in a software delivery, passes inspection and draws attention when system activity spikes.](story.jpg)

| Weekly update | Tests pass | Monitoring flags trouble |
| --- | --- | --- |
| LiteLLM 1.82.8 arrives. | A process started during testing tries to read cloud credentials. | Two Python processes make seven connections to an unexpected address. |

**Were records taken?** I found one request to export customer records among 235 database statements. The logs show neither what the database returned nor what crossed the network.

**What caught it?** Monitoring flagged a spike in resource use. I found no evidence that a control stopped the connections. My first recommendation was to replace any credentials that may have been exposed during testing.

[Read the report · Leadership brief on page 1, IT findings on page 2](IRONSPINE.pdf) · [Review KQL, results and Defender screenshots](evidence.md)

### What I learned on the second pass

I first wondered if someone had slipped a new job into the weekly update. I checked the package history, corrected my Defender time filter and widened the timeline to see what launched Python. AI wrote the KQL and coached me through Python startup. I could trace the parent and child processes, but I couldn’t prove which startup file triggered them.
