---
title: "My Recommended Vercel Firewall Rules for Next.js"
date: 2026-11-12T09:55:00+01:00
lastmod: 2026-11-12T09:55:00+01:00
virtbase: false
description: "Most traffic that hits a Next.js site on Vercel isn't people. These are the seven firewall rules I recommend to keep scanners, scrapers and known bad networks out."
tags: ["vercel", "next.js", "firewall"]
---

Put a Next.js site on Vercel and it won't take long until the first requests for `/.env` and `/wp-login.php` show up in your logs. None of this is a real attack, so the automated DDoS mitigation leaves it alone. It's just background noise from scanners, scrapers and networks that nobody should be receiving traffic from in the first place.

The Vercel Firewall lets you filter most of it out with a handful of custom rules. Below are the seven I recommend.

Order matters here. A `Bypass` rule only skips the rules that come after it, so keep the first rule at the top of your list.

## Bypass for machine-readable files

**Rationale:**

Machine-readable files should generally not be blocked by any firewall rules. They are tiny, mostly cached, and blocking them can affect legitimate bots and scrapers, as well as SEO.

With a `Bypass` rule, any further rules do not affect these paths.[^1] The automated DDoS mitigation still applies.[^2]

**Condition:** `Request Path` `Matches Expression`

**Contents (Example):**

```text
^/(robots\.txt|sitemap\.xml|llms\.txt|\.well-known/(security\.txt|api-catalog))$
```

_Identify the relevant files in your project and update this rule accordingly._

**Action:** `Bypass`

## Block bad ASNs

**Rationale:**

Autonomous systems that Spamhaus lists in its [ASN-DROP list](https://www.spamhaus.org/drop/asndrop.json) are known to be operated by malicious actors.[^3]

In most cases, these networks ignore abuse reports or knowingly host malware and other malicious tools. It is therefore recommended to block them.

Even though the list does not change very often, you should update this rule about every three months. This can be automated by fetching the `asndrop.json` file and applying the rule with the Vercel CLI.[^4]

**Condition:** `AS Number` `Matches Expression`

**Contents (Example):**

```text
^(245|2601|2702|3507|3563|5065|6060|6186|6207|6729|7411|7857|7907|8129|8649|9164|11527|13875|14576|14956|17447|17612|17994|18526|23865|24426|24544|24567|25288|25862|26132|26173|26561|26833|30490|31561|33042|33993|34450|34985|35478|35624|35830|36680|37707|38149|38337|38871|38946|39600|39720|40193|40665|40963|41155|42192|42397|42419|42505|42881|43444|43463|43481|43613|43668|43743|44208|44382|44386|44559|44801|46370|46664|47105|47890|47893|47926|47945|48090|48198|48214|48589|48693|49418|49443|49581|50236|51045|51124|51381|51396|51447|51511|51722|52209|53958|54497|54801|55154|55748|55933|56291|56362|56584|56873|57100|57415|57509|57523|58192|58854|58961|59425|59651|59683|60842|61432|61879|62206|62380|62864|63881|64050|131388|131750|131831|132359|132574|132827|132930|133320|133398|133488|133668|133692|133731|133994|134121|134176|134196|135271|135388|135392|135752|136250|136367|136923|137156|138687|138749|138808|138915|138968|140125|140129|140155|140184|140208|140787|140869|140941|141333|141567|141738|141803|141835|141836|141853|141875|142002|142062|142430|142519|142622|146887|147034|147211|147269|147287|147291|149181|149196|149197|149208|149242|149286|149978|150030|150036|150082|150091|150100|150101|150102|150604|150813|150860|151604|152149|152170|152192|152194|152327|152485|152486|154177|154206|197170|197176|197283|197450|197555|197769|198071|198189|198571|198926|198953|198981|199420|199457|199467|199804|200010|200051|200130|200373|200499|200593|200671|200699|200912|201249|201292|201380|201572|201626|201738|201813|201824|201836|202144|202171|202226|202267|202302|202306|202318|202383|202388|202412|202425|202481|202972|203044|203120|203154|203273|203319|203861|203950|203999|204428|204490|204502|204552|204610|204794|204868|204872|205083|205301|205329|205397|205486|205745|205770|205884|206005|206127|206305|206340|206378|206413|206479|206535|206560|206582|206590|206623|206644|206728|206744|206750|207043|207088|207566|207713|207812|207957|207986|208137|208185|208198|208241|208317|208525|208846|209121|209274|209373|209375|209396|209413|209425|209605|209847|209868|209883|209889|209896|209944|209946|209961|209963|209982|210006|210240|210316|210457|210530|210546|210558|210644|210654|210703|210705|210707|210714|210848|210950|211066|211121|211199|211238|211443|211663|211720|211762|211860|211922|211955|212017|212283|212448|212622|212651|212666|212867|213035|213137|213186|213200|213229|213373|213382|213388|213389|213438|213511|213652|213702|213753|213790|213897|213921|213995|213999|214018|214351|214357|214422|214497|214576|214927|214961|215117|215136|215183|215310|215311|215340|215376|215402|215439|215460|215474|215540|215590|215730|215731|215765|215925|215930|216078|216127|216246|216378|216475|218731|218732|218785|218974|218986|219048|219050|219067|219199|219326|219337|219502|266702|266724|327837|327952|328095|328819|328958|329007|394082|397081|397881|398638|398741|399073|399471|399979|400018|400171|400177|400328|400377|400506|400522|400641|400992|401142|401626|401696|401701|402075|402253|402647|403005)$
```

_This list was generated on 12 November 2026. Make sure to update it after copying._

**Action:** `Deny` `1h`

## Block Spamhaus DROP

**Rationale:**

Similar to ASN-DROP, Spamhaus publishes two other lists: [DROP](https://www.spamhaus.org/drop/drop_v4.json) and [DROPv6](https://www.spamhaus.org/drop/drop_v6.json).

Both lists contain IP address ranges of known malicious sources.[^5]

It is recommended to update this rule at least once a month, so that reassigned IP ranges are no longer blocked. This process can also be automated by fetching the `drop_v4.json` and `drop_v6.json` files and applying the rule with the Vercel CLI.[^4]

**Condition:** `IP Address` `Is any of`

**Contents (Example):**

![Vercel Firewall dashboard showing a Spamhaus DROP rule](./block-spamhaus-drop.png)

_Unfortunately, Vercel does not support more than 75 entries per condition. You will need to split the entries and chain the conditions with an `OR` operator, as seen in the image._

**Action:** `Deny` `1h`

## Deny malicious JA4 fingerprints

**Rationale:**

JA4 fingerprints are another way of identifying actors over the network, even across different IP addresses.[^6]

There are databases for JA4 digests, such as the FoxIO JA4+ database[^7] and the mapping file in the JA4 repository,[^8] but they may not be accurate. It is recommended to create this rule and add malicious JA4 digests whenever you notice an anomaly in the Vercel Firewall dashboard.

**Condition:** `JA4 Digest` `Is any of`

**Contents (Example):**

![Vercel Firewall dashboard showing a JA4 fingerprints rule](./deny-malicious-ja4-fingerprints.png)

**Action:** `Deny` `1h`

## Deny exploit probes

**Rationale:**

Since the recent disclosure of the PHP2Shell vulnerabilities,[^9] you will notice a high volume of exploit probes, even if your site doesn't run PHP at all.

This rule blocks common WordPress and PHP scanners, as well as scanners for secret files such as `.env`.

**Condition:** `Request Path` `Matches Expression`

**Contents (Example):**

```text
(^|/)\s*\.(env|git|svn|hg|aws|ssh|htaccess|htpasswd|DS_Store|vscode|idea|npmrc|docker|amplifyrc|dev\.vars)(/|\.|$)|/settings\.json$|/(wp-admin|wp-login\.php|xmlrpc\.php|wp-content|wp-includes|wp-json|wp-signup\.php|wp-activate\.php|wp-register\.php|register\.php|phpmyadmin|cgi-bin)|\.(php[0-9]?|asp|aspx|jsp|cgi|bak|old|sql|ini|log|swp)$
```

**Action:** `Deny` `1h`

## Honeypot

**Rationale:**

Depending on your site's content, many bots will scrape it daily. Some of them do not follow your `robots.txt` file.[^10]

To keep such bots from scraping your site, you can create a honeypot rule:

1. Add a `Disallow` statement to your `robots.txt` file:

   ```text
   User-Agent: *
   Disallow: /api/internal/config-export
   ```

   _Make sure that this path does not exist and looks like a valuable endpoint._

2. Add the Vercel Firewall rule below.

Now any bot that fetches this endpoint an ignores your `robots.txt` file gets banned automatically for one hour.

**Condition:** `Request Path` `Equals`

**Contents (Example):**

```text
/api/internal/config-export
```

**Action:** `Deny` `1h`

## Challenge or block high-risk countries

**Rationale:**

These countries are known sources of attacks according to the quarterly Cloudflare DDoS threat reports.[^11]

Depending on your setup, you either want to apply a browser challenge or block them completely.

**Condition:** `Country` `Is any of`

**Contents (Example):**

Argentina (AR), Bangladesh (BD), Brazil (BR), China (CN), Colombia (CO), Dominican Republic (DO), Ecuador (EC), Hong Kong (HK), Indonesia (ID), Mexico (MX), Pakistan (PK), Peru (PE), Philippines (PH), Singapore (SG), Taiwan (TW), Thailand (TH), Turkey (TR), Venezuela (VE), Vietnam (VN)

**Action:** `Challenge` `1h` (recommended) or `Deny` `1h`

{{< cta title="Virtbase VPS" button="See plans" >}}Not everything fits on Vercel. For the databases, workers and self-hosted services behind your Next.js app, Virtbase offers VPS hosting built on an open-source platform.{{< /cta >}}

[^1]: Vercel documentation, [WAF Rule Configuration](https://vercel.com/docs/vercel-firewall/vercel-waf/rule-configuration).
[^2]: Vercel documentation, [DDoS Mitigation](https://vercel.com/docs/vercel-firewall/ddos-mitigation).
[^3]: Spamhaus, [Don't Route Or Peer Lists (DROP)](https://www.spamhaus.org/blocklists/do-not-route-or-peer/), including ASN-DROP.
[^4]: Vercel documentation, [`vercel firewall` CLI reference](https://vercel.com/docs/cli/firewall).
[^5]: Spamhaus, [Don't Route Or Peer Lists (DROP)](https://www.spamhaus.org/blocklists/do-not-route-or-peer/).
[^6]: FoxIO, [JA4+ network fingerprinting](https://github.com/FoxIO-LLC/ja4).
[^7]: FoxIO, [JA4+ database](https://ja4db.com/).
[^8]: FoxIO, `ja4`: [`ja4plus-mapping.csv`](https://github.com/FoxIO-LLC/ja4/blob/main/ja4plus-mapping.csv).
[^9]: Arctic Wolf, [PHP2Shell: Critical PHP Vulnerabilities Enable Unauthenticated Remote Code Execution](https://arcticwolf.com/resources/blog/php2shell-critical-php-vulnerabilities-enable-unauthenticated-remote-code-execution/), 2026.
[^10]: RFC 9309, [Robots Exclusion Protocol](https://www.rfc-editor.org/rfc/rfc9309.html).
[^11]: Cloudflare, [DDoS Threat Report H1 2026](https://blog.cloudflare.com/ddos-threat-report-2026-h1) and [DDoS Threat Report 2026 Q3](https://blog.cloudflare.com/ddos-threat-report-2026-q3).
