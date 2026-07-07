[Austria Ediktsdatei Scraper](https://apify.com/regdata/austria-ediktsdatei-scraper?fpr=data)

# Austria Insolvency & Court Publications Scraper | Osterreichische Ediktsdatei

Scrape Austrian insolvency proceedings - bankruptcies, reorganizations, and debt settlements - from the official Ediktsdatei court database. No IWG license required. Pay-per-use alternative to the Ministry of Justice's formal API application.

## Quick Start

Click **Try it** and paste this input:

```
{
  "searchQuery": "Benko",
  "proceedingType": "all",
  "maxResults": 20
}
```

## Sample Output

```
{
  "debtorName": "SIGNA Development Selection AG",
  "caseNumber": "28 S 8/24h",
  "court": "Handelsgericht Wien",
  "proceedingType": "Konkursverfahren",
  "status": "Eroeffnung",
  "publicationDate": "15.01.2024",
  "administrator": "Dr. Andrea Gisinger, Rechtsanwaltin",
  "details": "Full publication text...",
  "creditorMeetingDate": "12.03.2024 um 09:00",
  "filingDeadline": "28.02.2024",
  "sourceUrl": "https://edikte.justiz.gv.at/edikte/id/idedi8.nsf/..."
}
```

## Pricing

| Volume | Cost |
| --- | --- |
| Start cost | $0.005 |
| Per result | $0.005 |
| ~100 results | ~$0.51 |
| ~1,000 results | ~$5.01 |
| ~10,000 results | ~$50.01 |

No subscriptions, no minimum commitment - pay only for what you use.

## Features

- **All insolvency types** - Konkursverfahren (bankruptcy), Sanierungsverfahren (reorganization), Schuldenregulierungsverfahren (debt settlement)
- **Structured output** - debtor name, case number, court, administrator, creditor meeting dates, filing deadlines
- **Full publication text** - complete text of each court publication for thorough analysis
- **Filter by state** - all 9 Austrian Bundeslander
- **Filter by date range** - search publications within specific periods
- **Filter by entry type** - initial entries only, changes only, or both
- **Automatic pagination** - follows all result pages

## Related Actors

- [WKO Business Directory Scraper](https://apify.com/regdata/wko-business-directory-scraper) - extract 620,000+ Austrian company records with contact details and trade licenses

Part of the **European Corporate Registry Data** suite by [regdata](https://apify.com/regdata).

## Input Parameters

| Parameter | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `searchQuery` | string | No | - | Debtor or company name (min. 3 characters) |
| `proceedingType` | string | No | `all` | Filter: Konkursverfahren, Sanierungsverfahren, Schuldenregulierungsverfahren, or all |
| `court` | string | No | - | Filter by court name (e.g. "Handelsgericht Wien") |
| `state` | string | No | `all` | Austrian federal state (Bundesland) |
| `dateFrom` | string | No | - | Publications from this date (YYYY-MM-DD) |
| `dateTo` | string | No | - | Publications until this date (YYYY-MM-DD) |
| `entryType` | string | No | `all` | Initial entries, changes, or all |
| `maxResults` | integer | No | 100 | Max results (0 = unlimited) |
| `proxyConfiguration` | object | No | - | Apify Proxy config (AT residential recommended) |

### More Input Examples

**Recent bankruptcies in Vienna:**

```
{
  "proceedingType": "Konkursverfahren",
  "state": "Wien",
  "maxResults": 50
}
```

**All insolvency publications from last month:**

```
{
  "dateFrom": "2026-03-01",
  "dateTo": "2026-03-31",
  "maxResults": 0
}
```

**Reorganization proceedings in Tirol:**

```
{
  "proceedingType": "Sanierungsverfahren",
  "state": "Tirol",
  "maxResults": 30
}
```

## Output Fields

| Field | Description |
| --- | --- |
| `debtorName` | Name of the debtor - person or company (Schuldner) |
| `caseNumber` | Court case number / Aktenzeichen (e.g. "28 S 8/24h") |
| `court` | Court name (e.g. "Handelsgericht Wien") |
| `proceedingType` | Konkursverfahren, Sanierungsverfahren, or Schuldenregulierungsverfahren |
| `status` | Current proceeding status (Eroeffnung, Aufhebung, etc.) |
| `publicationDate` | Date of publication (DD.MM.YYYY) |
| `administrator` | Insolvency administrator / Masseverwalter name |
| `details` | Full text of the publication (up to 5000 chars) |
| `creditorMeetingDate` | Date of creditor meeting if mentioned |
| `filingDeadline` | Deadline for filing claims if mentioned |
| `sourceUrl` | Direct URL to the publication on edikte.justiz.gv.at |

## Use Cases

- **Credit risk screening** - check if Austrian customers, suppliers, or partners are insolvent
- **Due diligence** - verify target companies before M&A transactions or investments
- **Supplier monitoring** - detect insolvency proceedings for key suppliers early with scheduled runs
- **Debt recovery** - monitor filing deadlines (Anmeldefrist) for debtors - never miss a deadline
- **KYC/AML compliance** - screen Austrian business partners against insolvency records

## Data Source & Compliance

Data comes from [edikte.justiz.gv.at](https://edikte.justiz.gv.at/) - the official court publication database operated by the Austrian Federal Ministry of Justice (Bundesministerium fur Justiz).

- **Public register** - all data is freely available to anyone with a web browser
- **Published by law** (Ediktsdateigesetz) for transparency and creditor protection
- **Coverage** - all 9 federal states, all Austrian courts
- No authentication or access controls are bypassed
- Rate limiting (2-3s between requests) ensures minimal server impact
- The official API requires an IWG license (formal application to the Ministry) - this Actor scrapes the free HTML pages instead

## European Business Data Suite

This Actor is part of a growing collection of European business data actors. No subscriptions, no minimum commitment - pay only for what you use.

| Country | Registry | Actor | What it does |
| --- | --- | --- | --- |
| **Austria** | **Ediktsdatei** | **This Actor** | Insolvency, court publications |
| Poland | eKRS | [Financial Statements](https://apify.com/regdata/poland-krs-financial-scraper) | Balance sheets, income statements |
| Poland | KRS | [Board Members](https://apify.com/regdata/krs-fullnames-scraper) | Full non-anonymized director names |
| Poland | KRZ | [Debtor Registry](https://apify.com/regdata/krz-debtor-scraper) | Bankruptcy, restructuring, enforcement |
| Poland | KNF | [Financial Supervision](https://apify.com/regdata/knf-registry-scraper) | 75,000+ regulated financial entities |
| Poland | MSiG | [Court Gazette](https://apify.com/regdata/msig-scraper) | Court announcements since 2001 |
| Poland | EKW | [Land Registry](https://apify.com/regdata/ekw-ksiegi-wieczyste-scraper) | Property ownership, mortgages |
| Poland | CRBR | [Beneficial Owners](https://apify.com/regdata/crbr-beneficial-owners-scraper) | UBO verification by NIP/KRS |
| Poland | UOKiK | [Abusive Clauses](https://apify.com/regdata/uokik-clauses-scraper) | 7,500+ banned contract clauses |
| Poland | BDO | [Waste Registry](https://apify.com/regdata/bdo-waste-registry-scraper) | 674,000+ waste management entities |

> **Full suite**: [apify.com/regdata](https://apify.com/regdata)

## Informationen auf Deutsch

### Was ist dieser Actor?

Dieser Actor ermoglicht das automatisierte Durchsuchen der **Ediktsdatei** (edikte.justiz.gv.at) - der offiziellen osterreichischen Datenbank fur gerichtliche Bekanntmachungen. Die Ediktsdatei enthalt alle Insolvenzverfahren (Konkurs, Sanierung, Schuldenregulierung), gerichtliche Versteigerungen und Firmenbuch-Bekanntmachungen in Osterreich.

Das Justizministerium bietet zwar einen Datenfeed an, dieser erfordert jedoch eine **IWG-Lizenz** mit formalem Antragsverfahren. Dieser Actor bietet eine einfache Alternative: strukturierte JSON-Daten, pay-per-use, ohne Lizenzvertrag.

### Fur wen?

- **Kreditrisiko-Manager** - Uberwachung der Zahlungsfahigkeit von Kunden und Lieferanten
- **Due-Diligence-Teams** - Prufung von Zielunternehmen vor Ubernahmen und Investitionen
- **Rechtsanwalte und Kanzleien** - Recherche von Insolvenzverfahren, Aktenzeichen und Masseverwaltern
- **Compliance-Abteilungen** - KYC/AML-Screening gegen Insolvenzregister
- **Inkassounternehmen** - Uberwachung von Anmeldefristen und Glaubigerversammlungen
- **Wirtschaftsauskunfteien** - Integration von Insolvenzdaten in Bonitatsberichte

### Welche Daten?

Der Actor liefert fur jede Veroffentlichung: Schuldnername, Aktenzeichen, Gericht, Verfahrensart (Konkurs/Sanierung/Schuldenregulierung), Verfahrensstand, Masseverwalter, Termin der Glaubigerversammlung, Anmeldefrist und den vollstandigen Bekanntmachungstext.

### Wie starten?

Starten Sie den Actor auf der Apify-Plattform mit dem Namen des Schuldners oder wahlen Sie Bundesland und Zeitraum. Die Ergebnisse werden als strukturiertes JSON geliefert. Fur automatisierte Uberwachung konnen Sie geplante Laufe einrichten und die Ergebnisse uber die Apify-API abrufen.

## Limitations

- Session establishment takes ~10-15 seconds (Puppeteer loads the Domino application)
- Detail page visits add 2-3 seconds per result (rate limiting for responsible scraping)
- The Ediktsdatei search requires at least 3 characters for name searches
- Results per search are subject to the Ediktsdatei's own pagination limits
- Processing time: ~15s for session + ~3s per result (detail page visit + rate limit)
- The Ediktsdatei may change its HTML structure without notice (Lotus Domino applications)

---

## Ediktsdatei - Osterreichische Insolvenzbekanntmachungen

Automatisierter Zugriff auf die Ediktsdatei der osterreichischen Justiz. Insolvenzverfahren, Sanierungsverfahren, Schuldenregulierungen, Zwangsversteigerungen und Firmenbuch-Bekanntmachungen. Keine API-Alternative verfugbar. Ideal fur Kreditrisikoanalyse, Insolvenzmonitoring und Immobilien-Zwangsversteigerungen.