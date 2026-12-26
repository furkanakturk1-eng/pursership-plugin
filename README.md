# Pursership

[Pursership](https://pursership.com) is the operations system ship agencies use to run port calls. This plugin connects Claude and Codex to your own Pursership account, so you can ask about your voyages, documents and mail, and have the records entered for you.

You need an existing Pursership account. [How the connection works](https://pursership.com/claude?lang=en)

## What you can ask

- *Which ships arrive this week, and which have documents missing?*
- *Enter this SOF into the port log of the Albert voyage.*
- *Check this vessel and its owner against the OFAC, EU and UN lists.*
- *Prepare a mail to the master about the missing documents.*

## Commands

| Command | What it does |
| --- | --- |
| `/pursership:daily-ops` | Today's arrivals, active voyages and open tasks |
| `/pursership:voyage-brief` | One voyage on one page: ship, port log, cargo, documents, PDA |
| `/pursership:closing-check` | What is still open before a voyage can be closed |
| `/pursership:process-jobs` | Reads the documents you sent from the Pursership panel |

## What it covers

- **Voyages:** port log and statement of facts, bunker and draft, cargo and B/L figures, closing check
- **People on board:** crew changes, visitors, parcels, petitions
- **Documents:** pre-arrival checklist, Master's Declaration, reading and filing uploaded documents
- **Costs:** proforma disbursement account (PDA)
- **Fleet:** ship records, IACS class registry search, sanctions check
- **Office:** companies, contacts, mail, tasks, reminders, team messages, settings

## What it can do in your name

With **full access**, the server's tools can:

- **Add and change** the records listed above, and your settings.
- **Send** email from your connected mailbox (or from Pursership's address if none is connected), missing-document mails to a voyage's mail groups, and messages to your team. They can also save automation rules that send mail on their own.
- **Delete** voyages with everything in them, and single records such as port log entries, documents, ships, companies, contacts, tasks and notes. This cannot be undone. They can also archive inbox mail, report it as spam or move it to trash.
- **Change access**, for administrators only: invite users, change their name or role, and disable accounts.

They cannot make payments and do not publish anything publicly. With **read only**, they cannot add, change, send or delete anything.

## Data access and privacy

- The plugin ships no local code, hook or script. It contains one remote MCP address, one skill and four commands.
- It connects only to `https://api.pursership.com`, over OAuth 2.1 with PKCE. You approve the connection on Pursership's own page.
- The tools can never do more than your own role can do in Pursership.
- Records can include crew names and passport or identity numbers, because port calls need them. The data the tools return is processed by your AI provider.
- Passwords, mailbox connections and access keys stay out of reach.
- To end the connection, open the AI agent window in Pursership and click **Disconnect**.

[Privacy policy](https://pursership.com/privacy) · [Terms](https://pursership.com/terms) · Support: info@pursership.com

## Install

**Claude Code**

```
/plugin marketplace add furkanakturk1-eng/pursership-plugin
/plugin install pursership@pursership
```

**Codex**

```
codex plugin marketplace add furkanakturk1-eng/pursership-plugin
codex plugin add pursership@pursership
```

The first request opens the Pursership permission page in your browser.

## Türkçe

Pursership, gemi acentelerinin liman operasyonunu yürüttüğü sistemdir. Bu eklenti Claude ve Codex'i kendi Pursership hesabınıza bağlar: seferlerinizi, belgelerinizi ve maillerinizi sorar, kayıtları ona girdirirsiniz. Kurulum komutları yukarıdakilerle aynıdır; ilk istekte açılan sayfada **Tam yetki** ya da **Yalnız okuma** seçersiniz. Ayrıntılar: [pursership.com/claude](https://pursership.com/claude)
