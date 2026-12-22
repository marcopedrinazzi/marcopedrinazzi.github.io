---
title: "Automated Threat Intelligence Analysis with n8n and Security Onion"
description: "Automation of threat intelligence analysis in Security Onion using n8n"
date: 2024-08-01
tags:
  - InTheCyber
  - Threat Intelligence
  - Open Source
externalUrl: "https://posts.inthecyber.com/automated-threat-intelligence-analysis-with-n8n-and-security-onion-a157a7c85ca7"
---

<figure>
<a href="/img/automated-threat-intelligence-analysis-with-n8n-and-security-onion/01.webp"><img eleventy:ignore src="/img/automated-threat-intelligence-analysis-with-n8n-and-security-onion/01.webp" alt="An onion monitoring alerts at a security operations desk." width="1792" height="1024" loading="lazy" decoding="async"></a>
</figure>

**Authors**: Marco Pedrinazzi, Tommaso Tosi.

Security automation involves using technology to handle security tasks previously done by hand. This speeds up how quickly security operations can respond to threats. By automating these processes from start to finish, it eases the workload for analysts, eliminates repetitive tasks, and shortens the time it takes to resolve issues \[2\]. Inspired by the work of Wes Lambert \[3\], we integrated [Security Onion](<https://securityonionsolutions.com/>), the leader open-source SOC platform, with several workflows made with [n8n](<https://n8n.io/>) but in our use case, we decided to focus exclusively on threat intelligence. We aim to automate, or at least speed up, threat intelligence analysis related to alerts.

The aim of each workflow is to do a reputation analysis of recurring and fundamental elements in SOC operations:

- IPs
- Hashes
- Domains
- CVEs

For each element in the list above, we created a workflow and we integrated into the [Action](<https://docs.securityonion.net/en/2.4/soc-customization.html#action-menu>) menu of the [Alerts](<https://docs.securityonion.net/en/2.4/alerts.html>) tab in Security Onion.

All the workflows are linked together in a main workflow called **Dispatcher**.

<figure>
<a href="/img/automated-threat-intelligence-analysis-with-n8n-and-security-onion/02.webp"><img eleventy:ignore src="/img/automated-threat-intelligence-analysis-with-n8n-and-security-onion/02.webp" alt="Dispatcher workflow" width="1480" height="712" loading="lazy" decoding="async"></a>
<figcaption>Dispatcher workflow</figcaption>
</figure>

The **Dispatcher workflow** exposes a webhook URL and by checking the query parameters in the URL is able to understand which workflow needs to be executed. We used the following parameters:

- `?ip=<ip>` =&gt; Calls the **IP workflow**
- `?domain=<domain>` =&gt; Calls the **Domain workflow**
- `?hash=<hash>` =&gt; Calls the **Hash workflow**
- `?cve=<rule name>` =&gt; Calls the **CVE Info workflow**

The **Respond to Webhook** nodes return an HTML report of the analysis. All the workflows are explained in detail in the following sections.

## Workflow #1 — IP

The **IP workflow** is structured as follows. The expected input is an IP address.

<figure>
<a href="/img/automated-threat-intelligence-analysis-with-n8n-and-security-onion/03.webp"><img eleventy:ignore src="/img/automated-threat-intelligence-analysis-with-n8n-and-security-onion/03.webp" alt="IP workflow" width="1495" height="679" loading="lazy" decoding="async"></a>
<figcaption>IP workflow</figcaption>
</figure>

This workflow is made of 4 key components:

- **Shodan IP Search**: this node searches the IP address in input on [Shodan](<https://www.shodan.io/>) using its API.
- **AbuseIPDB IP Search**: this node searched the IP address in input on [AbuseIPDB](<https://www.abuseipdb.com/>) using its API.
- **VirusTotal IP Search**: this node searches the IP address in input on [VirusTotal](<https://www.virustotal.com/gui/home/search>) using its API.
- **MISP IP Search**: this node searches the IP address in input in the attributes of our in-house [MISP](<https://www.misp-project.org/>) events using its API.

We chose this combination of components because we believe they can give a complete overview of the reputation of an IP address. Of course, other combinations of services exist. We integrated the MISP search to correlate the IP address with threat intelligence events.

The workflow then performs a **Field Extraction** for all 4 core nodes. The MISP and Shodan sub-flows are preceded by some **If** controls to handle the cases of missing data. Due to the structure of the JSON output of the MISP API, we chose to extract the necessary fields and aggregate the items in a single one and with the **Prepare MISP HTML** node, we created the HTML needed for the output. We reused and slightly adapted this code also for the **Hash** and **Domain workflows**.

```
const htmlArray = [];
for (const item of $input.item.json.misp_data) {
  const html = `IP found in <a href="${item.misp_link}" target="_blank">${item.misp_info}</a><br>`;
    htmlArray.push(html);
}
const finalHtml = htmlArray.join('\n');
return { html: finalHtml };
```

All the sub-flows converge in the **Merge** node that combines them and then the **Aggregate** node aggregates all the items in one. This aggregated data is used to generate the HTML output report. Here’s an example using the IP address `103.171.181.117`.

<figure>
<a href="/img/automated-threat-intelligence-analysis-with-n8n-and-security-onion/04.webp"><img eleventy:ignore src="/img/automated-threat-intelligence-analysis-with-n8n-and-security-onion/04.webp" alt="Example of the output produced by the IP workflow" width="1906" height="907" loading="lazy" decoding="async"></a>
<figcaption>Example of the output produced by the IP workflow</figcaption>
</figure>

We implemented a control on each field through n8n expressions to verify that the desired information was found. The same logic for controlling information was also applied to all other workflows. The report is built with [Bulma](<https://bulma.io/>).

## Workflow #2 — Hash

The **Hash workflow** is structured as follows. The expected input is a file hash in the format SHA256, SHA1, or MD5.

<figure>
<a href="/img/automated-threat-intelligence-analysis-with-n8n-and-security-onion/05.webp"><img eleventy:ignore src="/img/automated-threat-intelligence-analysis-with-n8n-and-security-onion/05.webp" alt="Hash workflow" width="1429" height="619" loading="lazy" decoding="async"></a>
<figcaption>Hash workflow</figcaption>
</figure>

This workflow is made of 4 key components:

- **VirusTotal Hash Search**: this node searches the file hash in input on [VirusTotal](<https://www.virustotal.com/gui/home/search>) using its API.
- **HybridAnalysis Hash Search**: this node searches the file hash in input on [HybridAnalysis](<https://www.hybrid-analysis.com/>) using its API.
- **MalwareBazaar Hash Search**: this node searches the file hash in input on [MalwareBazaar](<https://bazaar.abuse.ch/>) using its API.
- **MISP IP Search**: this node searches the file hash in input in the attributes of our in-house [MISP](<https://www.misp-project.org/>) events using its API.

We selected this mix of components as we believe they provide a comprehensive view of the file hash reputation. Naturally, other service combinations are possible. We included the MISP search to link the file hash with threat intelligence events.

We used the **Keep Original Hash** node to display the file hash in input in the final report.

The workflow, once the hash searches have been performed, executes a **Field Extraction** for all 4 core nodes. The Hybrid Analysis sub-flow does an aggregation of the output data before extracting the necessary fields, while the MISP sub-flow structure is the same as in the IP workflow. All the sub-flows converge in the **Merge** node that combines them and then the **Aggregate** node aggregates all the items in one. The latter is used as input for the creation of the HTML output report which is based, as in the IP workflow, on a template built with [Bulma](<https://bulma.io/>). We chose to display the last submission for Hybrid Analysis and the last file hash submitted for MalwareBazaar. This is an example of the HTML report produced using `d41969e5c7f59d3ad7a0fa8b5c5f3e64` as input.

<figure>
<a href="/img/automated-threat-intelligence-analysis-with-n8n-and-security-onion/06.webp"><img eleventy:ignore src="/img/automated-threat-intelligence-analysis-with-n8n-and-security-onion/06.webp" alt="Example of the output produced by the Hash workflow" width="1870" height="898" loading="lazy" decoding="async"></a>
<figcaption>Example of the output produced by the Hash workflow</figcaption>
</figure>

## Workflow #3 — Domain

The **Domain workflow** is structured as follows. The expected input is a domain.

<figure>
<a href="/img/automated-threat-intelligence-analysis-with-n8n-and-security-onion/07.webp"><img eleventy:ignore src="/img/automated-threat-intelligence-analysis-with-n8n-and-security-onion/07.webp" alt="Domain workflow" width="1435" height="703" loading="lazy" decoding="async"></a>
<figcaption>Domain workflow</figcaption>
</figure>

The workflow is made of 4 key components:

- **Shodan Domain Search**: this node searches the input domain on [Shodan](<https://www.shodan.io/>) using the filter `hostname` using its API.
- **VirusTotal Domain Search**: this node searches the input domain on [VirusTotal](<https://www.virustotal.com/gui/home/search>) using its API.
- **urlscan Domain Search**: this node searches the input domain on [urlscan](<https://urlscan.io/>) using its API. We filtered the results from the last 30 days.
- **MISP Domain Search**: this node searches the input domain in the attributes of our in-house [MISP](<https://www.misp-project.org/>) events using its API.

We opted for this combination of components because we think they offer a thorough assessment of a domain’s reputation. Other combinations of services are certainly possible. We incorporated the MISP search to correlate the domain with threat intelligence events.

We decided to use the **Keep Original Domain** node to preserve the original input domain, following the same logic used in the **Hash workflow**.

Likewise, as in the other workflows, once the API call of each main node is executed, the data gets processed, before getting merged and aggregated and then put in the final HTML Report built with [Bulma](<https://bulma.io/>). This is an example of the final report using the domain `akinasouls.fr` as input.

<figure>
<a href="/img/automated-threat-intelligence-analysis-with-n8n-and-security-onion/08.webp"><img eleventy:ignore src="/img/automated-threat-intelligence-analysis-with-n8n-and-security-onion/08.webp" alt="Example of the output produced by the Domain workflow" width="1920" height="918" loading="lazy" decoding="async"></a>
<figcaption>Example of the output produced by the Domain workflow</figcaption>
</figure>

## Workflow #4 — CVE Info

The **CVE Info workflow** is structured as follows. The expected input is a rule name containing a CVE ID inside.

<figure>
<a href="/img/automated-threat-intelligence-analysis-with-n8n-and-security-onion/09.webp"><img eleventy:ignore src="/img/automated-threat-intelligence-analysis-with-n8n-and-security-onion/09.webp" alt="CVE Info workflow" width="1258" height="447" loading="lazy" decoding="async"></a>
<figcaption>CVE Info workflow</figcaption>
</figure>

The **Extract CVE ID** node deals with the CVE extraction using a regular expression.

```
const out = $input.first();
const str = out.json.query.cve;
const regex = /\bCVE-\d{4}-\d{4,7}\b/i;
const match = str.match(regex);
if (match) {
  return {"cve":match[0]};
} else {
  return {"cve":"No CVE found"};
}
```

The **If** node checks if the regex was able to extract the CVE ID from the rule name. If no CVE ID is extracted, an HTML page saying that no CVE has been found is generated.

If the CVE ID extraction is successful, we used the [Vulnerability Lookup](<https://vulnerability.circl.lu/>) API to get the CVE details. Vulnerability Lookup is a tool built by the Computer Incident Response Center Luxembourg ([CIRCL](<https://www.circl.lu/>)). We trimmed down the result by extracting the most meaningful fields to us. To accomplish that, we used the **Fields Extraction** node.

This is an example of the final output. As in every workflow, the final report is built with [Bulma](<https://bulma.io/>). The output shows the details of `CVE-2024-37120` related to WordPress Tabs plugin &lt;= 4.0.6 vulnerable to XSS.

<figure>
<a href="/img/automated-threat-intelligence-analysis-with-n8n-and-security-onion/10.webp"><img eleventy:ignore src="/img/automated-threat-intelligence-analysis-with-n8n-and-security-onion/10.webp" alt="Example of the output produced by the CVE Info workflow" width="1917" height="733" loading="lazy" decoding="async"></a>
<figcaption>Example of the output produced by the CVE Info workflow</figcaption>
</figure>

In order to integrate the workflows in Security Onion 2.4.90, we customized the Action menu by adding the following code under `Administration –> Configuration –> soc –> actions`. Change `<your-n8n-instance-name>` accordingly to your deployment.

```
{"description":"IP Reputation","icon":"fa-external-link-alt","links":["https://<your-n8n-instance-name>/webhook/reputation?ip={value}"],"name":"IP Reputation","target":"_blank"}
{"description":"Domain Reputation","icon":"fa-external-link-alt","links":["https://<your-n8n-instance-name>/webhook/reputation?domain={value}"],"name":"Domain Reputation","target":"_blank"}
{"description":"Hash Reputation","icon":"fa-external-link-alt","links":["https://<your-n8n-instance-name>/webhook/reputation?hash={value}"],"name":"Hash Reputation","target":"_blank"}
{"description":"CVE Info","icon":"fa-external-link-alt","links":["https://<your-n8n-instance-name>/webhook/reputation?cve={value}"],"name":"CVE Info","target":"_blank"}
```

## Conclusion

We built several workflows with n8n with the aim to automate, or at least speed up, threat intelligence analysis and then we integrated them into Security Onion. The feedback from the SOC analysts was very positive and they felt improvements in terms of simplicity and speed of analysis. These workflows are meant to be a support for the initial alert triage and they are not meant to replace the analytical skills of a SOC Analyst. We are currently thinking and working to implement other SOC automation because we have seen their value and impact in a SOC.

We are aware that the workflows lack a strict input validation but being an internal project we felt it was OK to proceed in the way we did.

You can find the code of every workflow on our [GitHub repository](<https://github.com/inthecyber-group/securityonion-n8n-workflows>). Any contribution, feedback, or idea is welcome.

---

## Sources

\[1\] Microsoft Designer, Image Generator [https://designer.microsoft.com/image-creator](<https://designer.microsoft.com/image-creator>), 2024, Online, accessed: 08 August 2024

\[2\] Splunk, Automation and Orchestration, [https://www.splunk.com/en_us/solutions/automate-and-orchestrate-the-soc.html](<https://www.splunk.com/en_us/solutions/automate-and-orchestrate-the-soc.html>), 2024, Online, accessed: 02 August 2024

\[3\] Wes Lambert, Zero Dollar Detection and Response Orchestration with n8n, Security Onion, TheHive, and Velociraptor, [https://wlambertts.medium.com/zero-dollar-detection-and-response-orchestration-with-n8n-security-onion-thehive-and-10b5e685e2a1](<https://wlambertts.medium.com/zero-dollar-detection-and-response-orchestration-with-n8n-security-onion-thehive-and-10b5e685e2a1>), 2021, Online, accessed: 02 August 2024

[Read the original article](https://posts.inthecyber.com/automated-threat-intelligence-analysis-with-n8n-and-security-onion-a157a7c85ca7).
