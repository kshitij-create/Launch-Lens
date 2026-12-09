# VYUHA LENS — Client Access Workflow

When a client receives access to VYUHA LENS, they should experience a guided journey from **setup → market visibility → first insight → first action → weekly rhythm**. The goal is to make the platform useful in the first week, not just another dashboard.

## Workflow overview

```
1. Client receives access
2. Client completes secure onboarding
3. VYUHA LENS configures the market workspace
4. Client confirms competitors, products and channels
5. Platform connects approved data sources
6. Platform processes and structures market signals
7. Client reviews the Market Command Centre
8. Platform generates first evidence-based insights
9. Client reviews and approves a decision brief
10. Client assigns an action
11. Platform tracks progress and outcome
12. Client receives weekly market brief
13. Client expands scope and matures usage
```

# Step 1: Client receives access

## What happens

After the pilot agreement is signed, the client receives:

- A welcome email.
- A secure login link.
- A temporary password or single sign-on invitation.
- A link to the onboarding workspace.
- A short welcome guide.
- A scheduled onboarding call.

## Client sees

```
Welcome to VYUHA LENS

Your market command centre is ready to be configured.

Click below to set up your workspace.
```

## What the client does

- Clicks the secure access link.
- Sets a password or uses company SSO.
- Accepts the terms, privacy notice and data-processing terms.
- Completes basic profile details.
- Enters the workspace.

## What VYUHA LENS does

- Creates an isolated client workspace.
- Assigns the client an administrator role.
- Records the access event in the audit trail.

# Step 2: Client completes secure onboarding

## What happens

The client administrator completes the initial workspace setup.

## Client sees

```
Let’s set up your market workspace

1. Company details
2. Brand and category
3. Markets and channels
4. Team members
5. Data permissions
6. Business objective
```

## What the client enters

| Field              | Example                                          |
| ------------------ | ------------------------------------------------ |
| Company name       | ABC Beauty Pvt Ltd                               |
| Brand name         | ABC Beauty                                       |
| Primary category   | Premium skincare                                 |
| Markets            | India                                            |
| Priority cities    | Mumbai, Delhi NCR, Bengaluru                     |
| Channels           | Quick commerce, marketplaces, D2C                |
| Business objective | Protect conversion during competitor discounting |
| Primary user       | Category manager                                 |
| Secondary users    | Pricing, e-commerce, product, marketing          |

## What VYUHA LENS does

- Creates the client workspace.
- Sets the default market scope.
- Assigns roles and permissions.
- Creates the first business objective.
- Prepares the workspace for competitor and product setup.

# Step 3: VYUHA LENS configures the market workspace

## What happens

The VYUHA LENS team or the client administrator creates the initial market configuration.

## Client sees

```
Your workspace is being configured

Brand: ABC Beauty
Category: Premium skincare
Market: India
Channels: Quick commerce, marketplaces, D2C
Competitors: Pending confirmation
Products: Pending confirmation
```

## What is configured

- Client brand profile.
- Category definition.
- Product taxonomy.
- Competitor list.
- Competitor product list.
- Channel list.
- City or region list.
- User roles.
- Notification preferences.
- Business objective.

## What the client does

- Reviews the proposed configuration.
- Corrects missing products or competitors.
- Confirms the priority category.
- Confirms priority channels.
- Confirms the business objective.

# Step 4: Client confirms competitors, products and channels

## What happens

This is the most important onboarding step. The client defines **what market reality VYUHA LENS should monitor**.

## Client sees

```
Confirm your market scope

Which competitors should we track?
Which products and SKUs matter most?
Which channels should we monitor?
Which cities or regions are priority?
```

## Competitor confirmation

The client adds or confirms:

- Direct competitors.
- Emerging competitors.
- Competitor products and SKUs.
- Competitor priority level.

Example:

| Competitor   | Priority  | Products to track                  |
| ------------ | --------- | ---------------------------------- |
| Competitor A | High      | Face serum, moisturiser, sunscreen |
| Competitor B | High      | Face serum, night cream            |
| Competitor C | Medium    | Face serum                         |
| Competitor D | Watchlist | New market entrant                 |

## Product confirmation

The client adds:

- Own SKUs.
- Product variants.
- Pack sizes.
- Product categories.
- Key claims.
- Price bands.
- Priority products.
- Marketing Positioning

## Channel confirmation

The client confirms:

- Blinkit.
- Zepto.
- Instamart.
- Amazon.
- Flipkart.
- Nykaa.
- Brand website.
- Other approved channels.

## What VYUHA LENS does

- Creates competitor profiles.
- Creates product and SKU records.
- Links products to channels.
- Sets monitoring priorities.
- Prepares data-collection jobs.
- Flags missing information.

# Step 5: Platform connects approved data sources

## What happens

VYUHA LENS connects only approved and permitted sources.

## Client sees

```
Connect your approved data sources

Public web and marketplace signals
Advertising and campaign signals
Consumer review signals
News and regulatory signals
Client data uploads, if applicable
```

## Source types

| Source type         | Examples                                | What it provides                                |
| ------------------- | --------------------------------------- | ----------------------------------------------- |
| Quick commerce      | Blinkit, Zepto, Instamart               | Listings, price, availability, promotions       |
| Marketplaces        | Amazon, Flipkart, Nykaa                 | Listings, price, reviews, ratings               |
| Brand websites      | Competitor and client websites          | Product pages, claims, launches                 |
| Advertising         | Public ad libraries and campaign pages  | Creative, messaging, offers, campaign activity  |
| Consumer signals    | Reviews, social mentions, forums        | Sentiment, complaints, themes, emerging needs   |
| News and regulation | News, government and regulatory sources | Market news, policy updates, compliance signals |
| Client data         | Sales, CRM, support, surveys            | Internal performance and customer context       |

## What the client does

- Reviews the source list.
- Confirms which sources can be used.
- Uploads permitted internal data, if applicable.
- Confirms data-access permissions.
- Confirms notification preferences.

## What VYUHA LENS does

- Records approved sources.
- Sets refresh frequency.
- Starts initial data collection.
- Tracks source health.
- Flags inaccessible or restricted sources.

# Step 6: Platform processes and structures market signals

## What happens

The platform turns raw signals into structured, usable market data.

## Client sees

```
Initial data collection in progress

Pricing signals: 312 collected
Product listings: 48 processed
Consumer reviews: 1,240 processed
Advertising signals: 36 processed
Regulatory updates: 4 processed

Estimated completion: 24–48 hours
```

## Processing steps

```
Collect signals
      ↓
Remove duplicates
      ↓
Clean and standardise
      ↓
Match to brand, product and channel
      ↓
Classify signal type
      ↓
Create structured market record
      ↓
Prepare for market-event detection
```

## What gets structured

| Signal            | Structured output                                       |
| ----------------- | ------------------------------------------------------- |
| Product listing   | Brand, SKU, channel, title, price, availability         |
| Price change      | Previous price, new price, percentage change, timestamp |
| Promotion         | Discount type, offer, duration, channel                 |
| New launch        | Brand, product, category, launch date, claims           |
| Review            | Product, rating, sentiment, theme, date                 |
| Social mention    | Brand, product, theme, sentiment, date                  |
| Ad signal         | Competitor, campaign, creative, message, channel        |
| Regulatory update | Category, jurisdiction, rule, effective date            |

## What the client does

- Waits for initial processing.
- Reviews sample records if needed.
- Confirms product matching.
- Reports incorrect matches or missing products.

# Step 7: Client reviews the Market Command Centre

## What happens

Once the initial data is processed, the client receives access to the Market Command Centre.

## Client sees

```
Your Market Command Centre is ready

Category: Premium skincare
Market: India
Channel: Quick commerce
Period: Last 30 days

Competitors tracked: 4
Products tracked: 18
Price changes: 14
New launches: 5
Consumer themes: 12
Open actions: 0
```

## Main dashboard sections

- Priority market movements.
- Competitor activity.
- Pricing changes.
- New launches.
- Advertising signals.
- Consumer signals.
- Regulatory updates.
- Open actions.
- Weekly market brief.

## What the client does

- Explores the dashboard.
- Filters by category, channel, city and time period.
- Opens competitor profiles.
- Opens Product Truth Pages.
- Reviews priority market movements.
- Checks source evidence.
- Reads summaries.

# Step 8: Platform generates first evidence-based insights

## What happens

VYUHA LENS identifies meaningful market movements and creates evidence-linked insights.

## Client sees

```
3 high-priority market movements detected

1. Competitor A reduced price by 8% on quick commerce.
2. Competitor B launched a new 50 ml variant.
3. Consumer complaints about packaging increased by 22%.
```

## Insight structure

Every insight should show:

```
What changed
Why it matters
Who is affected
Evidence
Confidence
Limitations
Recommended action
```

## Example insight

```
Market Insight

Competitor A has reduced the price of its
30 ml face serum by 8% on Blinkit and Zepto.

Why it matters:
This may increase price competition in the
premium skincare category and affect conversion
for similarly priced products.

Affected products:
• Your Hydrating Face Serum — 30 ml
• Competitor B — Hydrating Serum

Evidence:
• Price history from approved quick-commerce listings
• Promotion details
• Consumer review themes
• Advertising activity

Confidence: High

Limitations:
Advertising spend is not directly observable.
Consumer signal is based on available reviews and mentions.

Recommended action:
Review pricing response and bundle strategy.

[View evidence] [Create decision brief]
```

## What the client does

- Reviews the insight.
- Opens the evidence.
- Checks whether the interpretation is correct.
- Requests revision if needed.
- Moves important insights to decision review.
  Assigns this tasks through our platform to other employee

# Step 9: Client reviews and approves a decision brief

## What happens

For high-priority insights, VYUHA LENS creates a decision brief.

## Client sees

```
Decision Brief

What changed:
Competitor A reduced price by 8%.

Why it matters:
May affect value perception and conversion.

Risks:
• Loss of price-sensitive customers
• Reduced market share
• Margin pressure

Response options:
• Match price
• Launch bundle
• Improve messaging
• Monitor

Recommended action:
Review pricing response.

Confidence: High

[Approve] [Request revision]
```

## What the client does

- Reads the brief.
- Reviews the evidence.
- Discusses internally if required.
- Approves the recommendation, selects another option or requests revision.
- Assigns this tasks through our platform to other employee

## What VYUHA LENS does

- Records the decision.
- Creates an action.
- Notifies the owner.
- Maintains the decision history.
- (And later when similar decisions has to be made it can show them this history)

# Step 10: Client assigns an action

## What happens

The approved decision becomes a trackable action.

## Client sees

```
Action Assigned

Review pricing response to Competitor A’s
quick-commerce discount.

Owner: Pricing lead
Due date: 3 days
Priority: High
Status: In progress

Linked insight:
Competitor A value push on quick commerce

[Mark complete]
```

## Action fields

| Field          | Example                                           |
| -------------- | ------------------------------------------------- |
| Action title   | Review pricing response                           |
| Description    | Assess margin impact and possible bundle response |
| Owner          | Pricing lead                                      |
| Due date       | 3 days                                            |
| Priority       | High                                              |
| Linked insight | Competitor A value push                           |
| Status         | In progress                                       |
| Outcome        | To be recorded after completion                   |

## What the client does

- Assigns the action to the right person.
- Sets a deadline.
- Adds internal notes.
- Tracks progress.
- Marks the action complete.
- Records the outcome.

# Step 11: Platform tracks progress and outcome

## What happens

VYUHA LENS connects the original market signal to the action and eventual result.

## Client sees

```
Outcome Tracking

Original insight:
Competitor A reduced price by 8%.

Decision:
Review pricing response.

Action:
Assess margin impact and bundle option.

Outcome:
Bundle response selected.
Conversion remained stable.

Learning:
Bundle response may be more effective
than direct price matching.
```

## Learning loop

```
Market signal
      ↓
Evidence-based insight
      ↓
Decision brief
      ↓
Human decision
      ↓
Assigned action
      ↓
Outcome
      ↓
Learning
      ↓
Improved future market context
```

## What the client does

- Records the result.
- Adds lessons learned.
- Updates the business objective if needed.
- Reviews recurring market patterns.

# Step 12: Client receives weekly market brief

## What happens

Every week, VYUHA LENS prepares a concise market brief.

## Client sees

```
Weekly Market Brief

Week: 1–7 December
Category: Premium skincare
Market: India
Channel: Quick commerce

Top market movements:
1. Competitor A reduced price by 8%.
2. Competitor B launched a 50 ml variant.
3. Consumer complaints about packaging increased.

Actions completed:
2 of 5

Open decisions:
1 high-priority decision pending review

Recommended focus:
Review pricing response and packaging feedback.
```

## Weekly brief sections

- Executive summary.
- Top market movements.
- Competitor changes.
- Pricing changes.
- New launches.
- Consumer-signal changes.
- Open actions.
- Completed actions.
- Recommended focus for next week.

## What the client does

- Reads the brief.
- Shares it with relevant teams.
- Reviews open actions.
- Approves new decisions.
- Requests deeper analysis if needed.

# Step 13: Client expands scope and matures usage

## What happens

After the initial workflow is working, the client expands coverage and use cases.

## Expansion options

| Expansion        | Example                                                |
| ---------------- | ------------------------------------------------------ |
| More competitors | Add private-label or emerging competitors              |
| More SKUs        | Add more variants and pack sizes                       |
| More channels    | Add marketplaces, D2C and social commerce              |
| More cities      | Add Delhi NCR, Bengaluru, Hyderabad                    |
| More data layers | Add advertising, regulation and client data            |
| More users       | Add product, sales, agency and leadership users        |
| More workflows   | Add launch monitoring, pricing review, campaign review |
| Phase 2          | Add scenario exploration and bounded agents            |

## Maturity model

| Stage   | Client behaviour                               |
| ------- | ---------------------------------------------- |
| Week 1  | Reviews dashboard and validates data           |
| Week 2  | Reviews insights and assigns first actions     |
| Week 3  | Uses weekly brief in team meetings             |
| Week 4  | Tracks outcomes and improves workflow          |
| Week 5  | Expands competitors, products and channels     |
| Week 6  | Uses the platform as a regular decision system |

# Client-facing onboarding checklist

Give the client this checklist:

```
Week 1: Get started

□ Log in securely
□ Complete company and brand details
□ Confirm category and market scope
□ Add competitors
□ Add products and SKUs
□ Confirm channels and cities
□ Invite team members
□ Assign roles
□ Define business objective
□ Review initial Market Command Centre

Week 2: Build decision rhythm

□ Review priority market movements
□ Open evidence behind insights
□ Review first decision brief
□ Assign first action
□ Set owner and deadline
□ Review weekly market brief

Week 3: Improve accuracy

□ Correct product matches
□ Add missing competitors
□ Confirm priority SKUs
□ Review consumer-signal themes
□ Provide internal data, if approved
□ Share feedback with VYUHA LENS team

Week 4: Measure value

□ Review actions completed
□ Review outcomes recorded
□ Identify time saved
□ Identify decisions improved
□ Decide which market areas to expand
□ Review pilot results with VYUHA LENS team
```

# Roles and responsibilities

| Role                       | Responsibility                                          |
| -------------------------- | ------------------------------------------------------- |
| Client administrator       | Owns workspace setup, users, roles and data permissions |
| Pricing lead               | Reviews pricing insights and pricing actions            |
| E-commerce lead            | Reviews channel, listing and availability signals       |
| Product lead               | Reviews launches, variants and product feedback         |
| Marketing lead             | Reviews campaigns, messaging and consumer signals       |
| Compliance lead            | Reviews regulatory updates and claim risks              |
| VYUHA LENS FDE             | Supports onboarding, configuration and weekly review    |


# Your one-line onboarding promise

> **In the first week, VYUHA LENS helps the client move from scattered market information to a clear, evidence-backed view of the market and a first accountable action.**
