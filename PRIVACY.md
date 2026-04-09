# AAA Steel Dashboard — Privacy Policy

**Effective date:** April 8, 2026
**Last updated:** April 8, 2026

This privacy policy describes how the AAA Steel Dashboard (the "App") collects, uses, stores, and protects information.

## 1. Nature of the App

The AAA Steel Dashboard is an internal-use-only application built by and for **AAA Steel Fabricators (Bison Steel, LLC)**, a structural and miscellaneous steel fabrication and installation company headquartered in Deerfield Beach, Florida.

The App is **not** distributed publicly, **not** available in any app marketplace, **not** offered to any third party, and is used solely by **Nathan Mikus**, the owner of Bison Steel, LLC, on private computing infrastructure owned by Bison Steel, LLC.

There are no external users. There is no signup form, login flow, or user account system, because there are no users other than the owner of the company that built the App.

## 2. Information the App Accesses

The App reads accounting data from Bison Steel's own QuickBooks Online company file via the official Intuit QuickBooks Online API. The data accessed includes:

- Invoices, including amounts, due dates, customer references, and balances
- Customers and customer balances
- Accounts receivable aging information
- Job cost and project budget data
- Payment records associated with invoices

**All data accessed by the App belongs to Bison Steel, LLC.** The App does not access, collect, or process data belonging to any other person, organization, or QuickBooks customer.

The App also reads:

- Public weather data from the U.S. National Weather Service API (no personal data)
- Public commodity pricing data from the Federal Reserve Economic Data (FRED) API and Yahoo Finance (no personal data)
- Internal Bison Steel files stored in the company's own Box, SharePoint, Google Drive, and Trello accounts, all owned by Bison Steel
- Internal Bison Steel project schedule data from Raken, owned by Bison Steel

## 3. How the Information Is Used

Information accessed by the App is used exclusively to:

- Render an internal executive dashboard viewable only by Nathan Mikus on a private network
- Generate a daily morning briefing delivered via a private Telegram channel viewable only by Nathan Mikus
- Compute internal alerts (tripwires) for AR aging, lien deadline risk, and similar internal business signals delivered to the same private Telegram channel

**The App does not:**

- Share data with any third party
- Sell data to anyone, ever
- Use data for marketing, advertising, profiling, or any commercial purpose other than the internal management of Bison Steel
- Transmit data outside Bison Steel's owned infrastructure, except (a) the necessary outbound API calls to Intuit, the National Weather Service, FRED, Yahoo Finance, and similar data providers for the purpose of fetching the data the App needs, and (b) delivery of summary data to a private Telegram channel that only Nathan Mikus can read

## 4. Data Storage

Data snapshots and derived analytics are stored locally on infrastructure owned and operated by Bison Steel, LLC, specifically:

- A private Mac at the Bison Steel office, encrypted at rest with Apple FileVault
- A private virtual private server owned by Bison Steel

All credentials (OAuth tokens, API keys, bot tokens) are stored locally in environment files protected by file system permissions and disk encryption. No credentials or business data are stored on third-party cloud services for the App's own purposes.

There are no analytics trackers, advertising trackers, telemetry collection, crash reporters, or third-party SDKs of any kind embedded in the App.

## 5. Data Retention

Snapshot files and derived data are retained on Bison Steel's owned infrastructure for as long as needed for internal business purposes. Bison Steel may delete this data at any time. Because the App processes only Bison Steel's own data, standard records-retention policies of Bison Steel govern.

## 6. Security

The App uses OAuth 2.0 for authentication to the QuickBooks API. Access tokens and refresh tokens are stored locally with file system permissions restricted to the owner account, on disk encrypted with Apple FileVault. Network traffic to all APIs is over HTTPS/TLS.

Because there are no external users, no signup, no public endpoint, and no shared infrastructure, the surface area of the App is limited to a single private machine.

## 7. Children

The App is an internal business tool. It is not directed to children and does not knowingly collect any information from children.

## 8. Changes to This Policy

If this policy changes, the change will be committed to this public repository. The "Last updated" date at the top of this document will reflect the date of the change.

## 9. Contact

Questions about this policy should be directed to:

**Nathan Mikus**
AAA Steel Fabricators (Bison Steel, LLC)
Deerfield Beach, Florida
*(contact email: see repository README)*
