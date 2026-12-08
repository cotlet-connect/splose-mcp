# splose API integration and MCP server: connect splose to ChatGPT, Claude and any AI agent

**splose API integration and MCP server by Cotlet.dev: yes, Claude, ChatGPT and other AI agents can work in your splose account.** splose has no official MCP server and no ChatGPT or Claude app; its REST API is on request, for the account owner only (checked 26 Nov 2026). Cotlet.dev connects your own signed-in splose account to any AI agent, so you ask in plain words and the AI helps you watch NDIS budgets, find visits without an invoice and chase overdue invoices.

## What you can ask

> Which NDIS clients will use up their funding period before it ends at the current booking rate? List remaining budget and booked sessions.

> List last week's completed appointments that still have no invoice, grouped by funder.

> Which invoices are unpaid after 14 days? Split plan managers, self managed and private clients and draft reminders.

> Which practitioners have appointments from this week without a progress note?

> Who has waited longest on the waitlist for OT, and which free slots this month match their availability?

## What allied health clinic owners and practice managers ask their AI to do in splose

From allied health clinic owners and practice managers' posts on Reddit, forums, review sites and the splose help center (checked 26 Nov 2026).

| Job | Ask your AI | Make it repeat |
|---|---|---|
| NDIS funding running out | "Which NDIS clients will use up their funding period before it ends at the current booking rate? List remaining budget and booked sessions." | Weekly |
| Appointments not yet invoiced | "List last week's completed appointments that still have no invoice, grouped by funder." | Weekly |
| Chase unpaid invoices | "Which invoices are unpaid after 14 days? Split plan managers, self managed and private clients and draft reminders." | Weekly |
| Missing progress notes | "Which practitioners have appointments from this week without a progress note?" | Weekly |
| Work the waitlist | "Who has waited longest on the waitlist for OT, and which free slots this month match their availability?" | When you ask |
| Win back inactive clients | "List clients with no appointment in 8 weeks and no discharge. Draft a check-in message for each." | Monthly |
| Cancellations and no shows | "How many cancellations and no shows did we have this month per practitioner, and which were short notice for NDIS cancellation billing?" | Monthly |
| Data to a sheet or Zapier | "Put this month's new referrals with source, funder and service into my sheet." | Your own endpoint, called from a sheet or n8n |

Your AI asks you before it sends, books, replies or changes anything. Payments stay in your hands.

## splose API

splose has a REST API with public docs, but only the account owner gets access, on request to support with a start date and planned uses (checked 26 Nov 2026). With Cotlet.dev you build your own splose API: show your AI agent a job once in your signed-in splose account, save it as an endpoint and call it from n8n, Make, Zapier or your own code. How it works: https://cotlet.dev/integrations/api/splose

Endpoints you can build in a few minutes (none of them exists until you build it):

- `new-referrals`: New clients or referrals with source, funder and service
- `ndis-budget-left`: NDIS cases with remaining funding and booked sessions
- `uninvoiced-appointments`: Completed appointments without an invoice
- `unpaid-invoices`: Invoices unpaid after N days by payer type
- `waitlist-longest`: Clients waiting longest for a service, with preferred days
- `book-appointment`: Book a client into a free slot and return the time

Call one with your Cotlet API key: `POST https://cotlet.dev/api/v1/custom/new-referrals`. One call runs up to 90 seconds, writes wait for your OK, payments are blocked.

## Connect in 2 minutes

Get your API key at https://cotlet.dev/app and export it as `COTLET_API_KEY`.

### Claude Code

```bash
claude mcp add --transport http cotlet https://cotlet.dev/mcp/v1 --header "Authorization: Bearer $COTLET_API_KEY"
```

### ChatGPT

Settings → Apps → add connector URL `https://cotlet.dev/mcp/v1`, then sign in with Cotlet.dev. No API key needed.

### Cursor

Copy `.cursor/mcp.json` from this repo into your project:

```json
{
  "mcpServers": {
    "cotlet": {
      "url": "https://cotlet.dev/mcp/v1",
      "headers": {
        "Authorization": "Bearer ${COTLET_API_KEY}"
      }
    }
  }
}
```

## Run it locally (stdio)

This repo is a real MCP server. It speaks MCP over stdio, lists its splose tools without any key, and forwards every tool call to the hosted Cotlet.dev server. The hosted URL above stays the recommended way. Use this when your client only starts local servers.

```json
{"mcpServers":{"splose":{"command":"uvx","args":["splose-mcp"],"env":{"COTLET_API_KEY":"your-key"}}}}
```

Or with Docker:

```bash
docker build -t splose-mcp .
docker run -i --rm -e COTLET_API_KEY splose-mcp
```

Tools: `splose_guide`, `splose_status`, `splose_open`, `splose_read`, `splose_click`, `splose_type`, `splose_close`. Without `COTLET_API_KEY` a tool call answers: "Set COTLET_API_KEY. Get a key at https://cotlet.dev/app".

## Command line

Python 3.10+, nothing else to install. From PyPI:

```bash
pip install splose-mcp        # or run it once: uvx splose-mcp connect
splose-mcp connect
```

Or straight from this repo:

```bash
export COTLET_API_KEY="your-key"
python3 splose_agent.py connect   # ready config for Claude Code, Cursor, ChatGPT
python3 splose_agent.py status    # is splose ready in your Cotlet.dev account
python3 splose_agent.py guide     # splose screens and sign-in link
python3 splose_agent.py read      # open splose, read the page, close the browser
python3 splose_agent.py tools     # list Cotlet.dev tools
python3 splose_agent.py serve     # start the stdio MCP server (same as no argument)
```

## What you can ask your AI to do in splose

These are real jobs splose users asked about. Cotlet lets ChatGPT, Claude or any MCP client do them in your own signed-in splose account.

### NDIS funding and budgets

#### Can AI check NDIS budgets in splose and tell me which clients will run out of funding?

Yes. splose splits a case budget into funding periods and warns when you overbook. With Cotlet, ChatGPT or Claude reads the budget left and the booked sessions on each case in your signed-in splose account and lists the clients who will run out first.

Ask your agent: "Read the funding periods on my NDIS cases in splose and list clients who will use up their budget before the period ends at the current booking rate."

As an API endpoint: Yes. Do the check once with your agent in Cotlet and save it as an endpoint, then call it every Monday from n8n, Make, Zapier or a script.

### Invoices and payments

#### Can AI find splose appointments that haven't been invoiced?

Yes. splose can invoice in batches, but it does not flag what was missed. With Cotlet, your agent lists last week's completed appointments with no invoice in your signed-in splose account, grouped by funder. Nothing changes until you say yes.

Ask your agent: "List last week's completed splose appointments that still have no invoice, grouped by funder, with client, practitioner and date."

As an API endpoint: Yes. Save the check as an endpoint in Cotlet and call it every Friday from n8n, Make or Zapier to send the list to your bookkeeper.

#### Can AI chase unpaid splose invoices from plan managers?

Yes. splose has an Aged Debtors report and automatic reminders. With Cotlet, your agent reads unpaid invoices in your splose account, splits plan managers, self managed and private clients, and drafts a reminder for each. Nothing is sent until you say yes.

Ask your agent: "List splose invoices unpaid after 14 days, split plan managers, self managed and private clients, and draft a reminder for each payer."

As an API endpoint: Yes. Save the unpaid invoice list as an endpoint in Cotlet and call it every week from n8n, Make or Zapier.

#### Can AI report short notice cancellations in splose for NDIS billing?

Yes. splose records cancellation reasons and can apply a fee or mark an appointment do not invoice by notice period. With Cotlet, your agent reads this month's cancellations and no shows per practitioner and lists the short notice ones that may be billable. Nothing changes until you say yes.

Ask your agent: "Count this month's splose cancellations and no shows per practitioner and list the short notice ones that may be billable under NDIS rules."

As an API endpoint: Yes. Save the monthly count as an endpoint in Cotlet and call it on the first of each month from n8n, Make or a script.

### Notes and documentation

#### Can AI check which splose appointments are missing progress notes?

Yes. splose has progress note templates but no weekly list of what is still unwritten. With Cotlet, your agent reads this week's appointments in your signed-in splose account and lists each practitioner's appointments without a progress note.

Ask your agent: "List this week's splose appointments that have no progress note, grouped by practitioner, with client and date."

As an API endpoint: Yes. Save the check as an endpoint in Cotlet and call it every Friday afternoon from n8n, Make or Zapier to email each practitioner.

### Waitlist and clients

#### Can AI match waitlist clients to free slots in splose?

Yes. splose shows waitlist matches in the calendar, sorted by who has waited longest. With Cotlet, your agent reads the waitlist and free slots in your signed-in splose account, matches clients to slots for a service such as OT and books them. Nothing is booked until you say yes to the rule once. After that it runs on its own.

Ask your agent: "List who has waited longest on the splose waitlist for OT and which free slots this month match their preferred days."

#### Can AI find inactive splose clients and draft a check-in?

Yes. With Cotlet, your agent lists clients in your signed-in splose account with no appointment in 8 weeks and no discharge, then drafts a short check-in message for each. Nothing is sent until you say yes.

Ask your agent: "List splose clients with no appointment in 8 weeks and no discharge, and draft a short check-in message for each."

As an API endpoint: Yes. Save the inactive client list as an endpoint in Cotlet and call it monthly from n8n, Make or Zapier.

### Data to sheets and Zapier

#### How do I get splose data, such as new referrals, into Google Sheets or Zapier?

Yes. splose has no Zapier app, and its API needs owner approval and a paid plan. With Cotlet, your agent reads this month's new referrals with source, funder and service in your signed-in splose account and adds them as rows to your Google Sheet. Nothing is added until you say yes.

Ask your agent: "Add this month's new splose referrals to my Google Sheet, one row each with source, funder and service."

As an API endpoint: Yes. Save the referral read as an endpoint in Cotlet that returns JSON, and call it weekly from n8n, Make or Zapier to fill your sheet.

## Questions from splose users

**Does splose have an API?**

splose has a REST API with public docs, but only the account owner gets access, on request to support with a start date and planned uses (checked 26 Nov 2026). With Cotlet.dev you build your own splose API on your signed-in account and call it from n8n, Make or your own code: https://cotlet.dev/integrations/api/splose

**How do I connect splose to ChatGPT?**

Add Cotlet.dev as an app in ChatGPT (Settings → Apps, connector URL `https://cotlet.dev/mcp/v1`), sign in to splose once in your Cotlet.dev Cloud Browser, and ask ChatGPT in plain words. No code and no splose API key.

**Is there a way to use Claude with splose?**

Yes. In Claude Code run the one-line `claude mcp add` command above; in the Claude app add `https://cotlet.dev/mcp/v1` as a custom connector. Claude then works in your own splose account.

**Is there a splose MCP server?**

splose has no official MCP server for your account. Cotlet.dev is a hosted MCP server that works in your own splose account for you, with Claude, ChatGPT, Cursor, Codex, n8n, Make and Zapier.

**splose gives API access only on request. Do I need it for this?**

No. Your AI works in your own signed-in splose account on the same screens you use, so you do not need to ask support for API access.

**Can AI watch NDIS plan budgets in splose?**

Yes. It reads each client's plan and support items, lists the budgets running low and drafts a reminder after your OK.

## Find it on

- [splose on Cotlet.dev](https://cotlet.dev/integrations/mcp/splose?utm_source=github&utm_medium=readme&utm_campaign=splose&utm_content=find)
- [PyPI package splose-mcp](https://pypi.org/project/splose-mcp/)
- [Odel](https://odel.app/modules/cotlet/splose)
- [mcpbeat](https://mcpbeat.com/mcp-servers/cotlet/splose/)

## Also works with

- [Mangomint MCP](https://github.com/cotlet-connect/mangomint-mcp)
- [Wanderlog MCP](https://github.com/cotlet-connect/wanderlog-mcp)
- [SmugMug MCP](https://github.com/cotlet-connect/smugmug-mcp)
- [Garmin Connect MCP](https://github.com/cotlet-connect/garmin-mcp)
- [Housecall Pro MCP](https://github.com/cotlet-connect/housecall-pro-mcp)
- [Medium MCP](https://github.com/cotlet-connect/medium-mcp)
- [Crexi MCP](https://github.com/cotlet-connect/crexi-mcp)
- [DistroKid MCP](https://github.com/cotlet-connect/distrokid-mcp)
- [LinkedIn MCP](https://github.com/cotlet-connect/linkedin-mcp)
- [EstimateOne MCP](https://github.com/cotlet-connect/estimateone-mcp)
- [Google Search Console MCP](https://github.com/cotlet-connect/google-search-console-mcp)
- [Lichess MCP](https://github.com/cotlet-connect/lichess-mcp)
- [Strava MCP](https://github.com/cotlet-connect/strava-mcp)
- [StreamElements MCP](https://github.com/cotlet-connect/streamelements-mcp)
- [Meetup MCP](https://github.com/cotlet-connect/meetup-mcp)
- [AccuRanker MCP](https://github.com/cotlet-connect/accuranker-mcp)
- [GetYourGuide MCP](https://github.com/cotlet-connect/getyourguide-mcp)
- [Idealista MCP](https://github.com/cotlet-connect/idealista-mcp)
- [Riverside MCP](https://github.com/cotlet-connect/riverside-mcp)
- [Udemy MCP](https://github.com/cotlet-connect/udemy-mcp)
- [Faire MCP](https://github.com/cotlet-connect/faire-mcp)
- [Teachable MCP](https://github.com/cotlet-connect/teachable-mcp)
- [Vagaro MCP](https://github.com/cotlet-connect/vagaro-mcp)
- [Buildertrend MCP](https://github.com/cotlet-connect/buildertrend-mcp)
- [Zoopla MCP](https://github.com/cotlet-connect/zoopla-mcp)
- [Dribbble MCP](https://github.com/cotlet-connect/dribbble-mcp)
- [Hostelworld MCP](https://github.com/cotlet-connect/hostelworld-mcp)
- [Mashvisor MCP](https://github.com/cotlet-connect/mashvisor-mcp)
- [Rent Manager MCP](https://github.com/cotlet-connect/rent-manager-mcp)
- [ThriveCart MCP](https://github.com/cotlet-connect/thrivecart-mcp)
- [Fresha MCP](https://github.com/cotlet-connect/fresha-mcp)
- [Booksy MCP](https://github.com/cotlet-connect/booksy-mcp)
- [BookingKoala MCP](https://github.com/cotlet-connect/bookingkoala-mcp)
- [Milanote MCP](https://github.com/cotlet-connect/milanote-mcp)
- [Partiful MCP](https://github.com/cotlet-connect/partiful-mcp)
- [Contractor Foreman MCP](https://github.com/cotlet-connect/contractor-foreman-mcp)
- [Pixieset MCP](https://github.com/cotlet-connect/pixieset-mcp)
- [GlossGenius MCP](https://github.com/cotlet-connect/glossgenius-mcp)
- [ZenMaid MCP](https://github.com/cotlet-connect/zenmaid-mcp)
- [AroFlo MCP](https://github.com/cotlet-connect/aroflo-mcp)
- [Simpro MCP](https://github.com/cotlet-connect/simpro-mcp)
- [Workiz MCP](https://github.com/cotlet-connect/workiz-mcp)
- [Kickserv MCP](https://github.com/cotlet-connect/kickserv-mcp)
- [Service Autopilot MCP](https://github.com/cotlet-connect/service-autopilot-mcp)
- [Mindbody MCP](https://github.com/cotlet-connect/mindbody-mcp)
- [DaySmart MCP](https://github.com/cotlet-connect/daysmart-mcp)
- [Acuity Scheduling MCP](https://github.com/cotlet-connect/acuity-scheduling-mcp)
- [Jane App MCP](https://github.com/cotlet-connect/jane-app-mcp)
- [FieldEdge MCP](https://github.com/cotlet-connect/fieldedge-mcp)
- [Phorest MCP](https://github.com/cotlet-connect/phorest-mcp)
- [DINGG MCP](https://github.com/cotlet-connect/dingg-mcp)
- [Invoice Simple MCP](https://github.com/cotlet-connect/invoice-simple-mcp)
- [PhotoShelter MCP](https://github.com/cotlet-connect/photoshelter-mcp)
- [RazorSync MCP](https://github.com/cotlet-connect/razorsync-mcp)
- [ShootProof MCP](https://github.com/cotlet-connect/shootproof-mcp)
- [Invoice2go MCP](https://github.com/cotlet-connect/invoice2go-mcp)
- [Appointy MCP](https://github.com/cotlet-connect/appointy-mcp)
- [Contractor+ MCP](https://github.com/cotlet-connect/contractor-plus-mcp)
- [Petpooja MCP](https://github.com/cotlet-connect/petpooja-mcp)
- [Teachers Pay Teachers MCP](https://github.com/cotlet-connect/teachers-pay-teachers-mcp)
- [Bloom MCP](https://github.com/cotlet-connect/bloom-mcp)
- [hipages MCP](https://github.com/cotlet-connect/hipages-mcp)
- [ServiceSeeking MCP](https://github.com/cotlet-connect/serviceseeking-mcp)
- [MyJobQuote MCP](https://github.com/cotlet-connect/myjobquote-mcp)
- [MyBuilder MCP](https://github.com/cotlet-connect/mybuilder-mcp)
- [Yelp for Business MCP](https://github.com/cotlet-connect/yelp-for-business-mcp)
- [Rosie MCP](https://github.com/cotlet-connect/rosie-mcp)
- [Roofr MCP](https://github.com/cotlet-connect/roofr-mcp)
- [FieldPulse MCP](https://github.com/cotlet-connect/fieldpulse-mcp)
- [YourTradebase MCP](https://github.com/cotlet-connect/yourtradebase-mcp)
- [JobNimbus MCP](https://github.com/cotlet-connect/jobnimbus-mcp)
- [Ascora MCP](https://github.com/cotlet-connect/ascora-mcp)
- [eLocal MCP](https://github.com/cotlet-connect/elocal-mcp)
- [Alto MCP](https://github.com/cotlet-connect/alto-mcp)
- [Rightmove Plus MCP](https://github.com/cotlet-connect/rightmove-plus-mcp)
- [TurboTenant MCP](https://github.com/cotlet-connect/turbotenant-mcp)
- [Innago MCP](https://github.com/cotlet-connect/innago-mcp)
- [Property Finder MCP](https://github.com/cotlet-connect/property-finder-mcp)
- [LoopNet MCP](https://github.com/cotlet-connect/loopnet-mcp)
- [Dotloop MCP](https://github.com/cotlet-connect/dotloop-mcp)
- [SkySlope MCP](https://github.com/cotlet-connect/skyslope-mcp)
- [ShowingTime MCP](https://github.com/cotlet-connect/showingtime-mcp)
- [connectMLS MCP](https://github.com/cotlet-connect/connectmls-mcp)
- [WebPT MCP](https://github.com/cotlet-connect/webpt-mcp)
- [Tebra MCP](https://github.com/cotlet-connect/tebra-mcp)
- [ChiroTouch MCP](https://github.com/cotlet-connect/chirotouch-mcp)
- [ChiroFusion MCP](https://github.com/cotlet-connect/chirofusion-mcp)
- [Semble MCP](https://github.com/cotlet-connect/semble-mcp)
- [Nookal MCP](https://github.com/cotlet-connect/nookal-mcp)
- [Cliniko MCP](https://github.com/cotlet-connect/cliniko-mcp)
- [Gentu MCP](https://github.com/cotlet-connect/gentu-mcp)
- [Physitrack MCP](https://github.com/cotlet-connect/physitrack-mcp)
- [All apps connected through Cotlet.dev](https://github.com/cotlet-connect)

---

More: https://cotlet.dev/integrations/mcp/splose?utm_source=github&utm_medium=readme&utm_campaign=splose

Start free: https://cotlet.dev/signup?app=splose&utm_source=github&utm_medium=readme&utm_campaign=splose
