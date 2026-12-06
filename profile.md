# About John Warnicke

John Warnicke is a Solutions Architect and Senior Network Engineer with 15+ years across software development, automation, and enterprise/service-provider networking, on-prem and in the cloud.

## Financial exchange connectivity — Lumen Technologies / CenturyLink (2015–2020)

Five years on the financial desk, rising from IT Operations Tech II to Senior Network Engineer. He supported and ran the global exchange network carrying Thomson Reuters/Refinitiv/LSEG market data: direct CME feeds, managed FINRA connections for large clients, low-latency trading connectivity and managed hosting. As Senior Network Engineer he was the highest level of technical escalation and turned up new financial exchange services.

## Python automation platform — Lumen (2020–2024)

As Lead Solutions Architect, he designed and built the team's large-scale Python bot platform: template-driven auto-deploy, prebuilt OAuth2 integrations to Microsoft Graph and ServiceNow, ticketing functions, and skill bots that logged into network devices to run status checks and changes. Monitoring scripts logged in and opened tickets automatically in response to network events. Full DevOps ownership alongside it: GitHub Actions, Jenkins pipelines (including a migration from Groovy shared libraries to shell scripts), Helm charts, Bicep, dev containers — deploying to vanilla Kubernetes and Rancher, administering all K8s namespaces.

## Service-provider networking

Arista and Ansible automation, Itential orchestration; Cisco Nexus switches as managed customer-edge devices (failover pairs), running L3 routing and multicast routing in VRFs; Juniper QFX 5200s as backbone PEs; Nokia 7750s for L3VPN customer VPRNs; DWDM/optical transport; exchange handoffs with IGMP joins and rendezvous points. Deep protocol work: BGP, MPLS, RSVP-TE, IS-IS, OSPF, IP multicast.

## Voice/video over IP — UNC Chapel Hill (1999–2002)

Ran a converged H.323 voice/video environment; worked on ViDeNet and VCONS FalconIP. Spoke at Internet2 (Washington, DC, 2001) and NorduNet 2000 (Helsinki) on video-over-IP.

## Earlier roles

AT&T (Network Support Engineer), HCL (remote desktop services), Connexion Technologies (voice/video/data), Duke University Medical Center (departmental IT manager; desktop support), Infosystems Technology (consultant).

## AI agentic development — autonomous multi-agent coding crew (Nov 2026–present)

Designed, built, and operates an autonomous multi-agent coding crew (Planner → Builder → Reviewer → Merger) on the Microsoft Agent Framework in Python, running on Microsoft Foundry models (GPT-6.2 Sol) hosted on Azure Container Apps. The crew takes GitHub issues to merged, deployed PRs with no human intervention: it plans, builds, reviews its own work, fixes its own CI failures and stalls, and merges — with ledger-based spend tracking (per-task caps, hard budget stop) and a deterministic rollback watch on every deploy. Operates it daily at a hard pace (one night: six merges, four fully green deploys). Public repo: github.com/warni001/agent-crew.

## Current work

Building an open portfolio project: a Python Microsoft Teams bot framework on Azure (Bot Service, Key Vault, OpenTelemetry → Azure Monitor) with a public WebChat demo — the bot you're talking to now.

## Education & credentials

Phillips Exeter Academy, class of 1997. ITIL certified.

## Representative technical environment

Python, Perl, PowerShell, Bash; Azure, Microsoft Foundry, Agent Framework, Kubernetes, Rancher, Docker, Helm, Bicep; Jenkins, GitHub Actions; Ansible, Itential; Cisco IOS/IOS-XE, JunOS; ServiceNow, Remedy; Wireshark, Corvil.

## Raw notes — Lumen stories (Dec 5, 2026; to clean up)

Raw material from John's own telling, not yet edited into resume form.

### The master logfile beast — APAC night shift

On the APAC night shift he built alerts on everything in the master network logfile on the main aggregation jump host — all the alarms fed into one huge text file, with regex loops built in, compiled Perl. About 25,000 new lines per loop, which took a couple of seconds to run. He didn't nice the cron job for about 2 years, until a sysadmin said they noticed he was pegging the CPU all the time — everything was still working, they were just wondering why. He threw `nice` in front of it and no one ever said anything again.

No one noticed — that's the kicker. He was afraid for the first few months that the other shoe was going to drop at any moment. When they finally did come calling, he already knew the folks in question from all his tooling around, and they were sheepish because they knew how it reflected on them — he was like "yeah, I've been doing that for years." All they asked was "would you mind giving it a lower priority" — never even asked what he was doing it for.

Correction from John: that wasn't the language's fault, that was sloppy sysadmins on a jump box used primarily to run scripts by whoever. That freedom drove a lot of innovation — but some pretty important things lived on that box. He was scanning all the alarms, but they were one group in the company and not a huge one.

Working nights on the desk was like being in the military: a whole lot of waiting followed by interludes of terrifying intensity. He was cool — the worst events were ones he had handled before an auto ticket even cut. He knew about the outage before the CUSTOMER did.

### The diagnostic workflow — MPLS / RSVP-TE fault isolation

He needed his diagnostic data NOW. First he caught the MPLS tunnel down alarms, then referenced an RSVP-TE trace that captured all the routers and interfaces — it rescanned when the stable tunnel path went down, so even if the tunnel was unlocked and came back up on a different path he could both monitor that and check for any single point of failure — to check for interface up/down events that matched on the locked path (they had red/blue locked-down paths for resiliency), and checked a table of impacted customer services. So he had everything he needed to escalate to the NOC, tell them it was impacting the financial network so to handle as a P1, and notify the customer of the outage complete with impacts and instant fault isolation.

### PDN product for LSEG — deep integration

With the PDN product for LSEG (London Stock Exchange Group), he helped design the alarming and set up integration to their alarm management system — they emitted JSON detailing the outage concurrently with their own alarming, plus extra monitoring designed just for them.

Deep integration = sticky customers. That contract will last the lifetime of that LSEG product.

LSEG had a 10-minute SLA to notify their customers of any impacting outage, from the incident start time. Only their integration made that possible, and they had contracts with their customers before the product even got built. The whole product would have failed in a costly legal rain of fire if not for what they did for them.

It took a year and a half satisfying them between dev work (pretty short really) and collaborative testing (forever).

Origin: when they first came to senior management they were told it couldn't be done. The EPM (Enhanced Performance Monitoring) guys and John talked about it and spitballed how it could be done, and then fought management until they accepted that maybe it could be, and only then was the customer told they'd negotiate on price but they could do it. They enlisted the customer to force management to accept their plan. $20M+ in MRR talks pretty loud.

It was a sweet sweet victory, and a huge part of what got him noticed by the transformation group in Advanced Services — one of the things, not the only one.
