---
title: "Build Agent Native or Go Out of Business"
summary: "Agents are the next step in how people get things done. They work for the customer, and they already work. Most software isn't ready for them, and whoever adapts first gets the demand. Why I think this decides who stays in business, what agent native means, why Amazon is making a mistake, and what it looks like for a library."
date: "Dec 20 2026"
tags:
  - AI
  - Agents
  - MCP
  - Product Strategy
  - Software Architecture
  - Open Source
---

# Build Agent Native or Go Out of Business

Everything should be agent native. Your product, your API, your website, your internal tools, your open source library. An agent should be able to use all of it as well as a person can.

I don't mean that as a nice extra for next year's roadmap. It's economics. Agents are the next step in how people get things done, and they work for the customer, so more and more demand will flow through them. But most of the world was built for human eyes and human clicks, and it isn't ready. Whoever adapts first gets that demand. Whoever doesn't loses it to a competitor that did, quietly at first and then fast. That's how businesses go under.

Let me start with an old story and then make the case.

## The Heinzelmännchen

Cologne, so the legend goes, once had the Heinzelmännchen. Little house spirits who came out at night while the town was asleep and did everyone's work. The baker woke up and the bread was baked. The tailor found the coat finished on his table. (If you didn't grow up in Germany, think of the elves and the shoemaker.)

Then the tailor's wife got curious. She scattered peas on the stairs to catch a glimpse of them, the Heinzelmännchen slipped and tumbled down the steps, and they left in anger. They never came back.

It's a fairy tale, obviously. But it's what people have always wanted: helpers who know what needs doing and get it done while you're busy with something else. With agents, we're getting exactly that. Not for everything yet, but for a growing share of digital work, the Heinzelmännchen are real now.

## It Already Works

Take email. In 2022 you pasted your draft into ChatGPT, asked it to sound more professional, copied the result back into your mail client and hit send yourself. That already feels like ancient history.

Today you say "Reply to Anna, Thursday works, and ask her to send the slides beforehand", often out loud, and the agent does the rest. It reads the thread, writes the reply in your tone and sends it. If your mail provider has an MCP server, the agent uses that. If not, it opens the web client in a browser and clicks through it like you would. And if that fails too, it operates the desktop app directly: looks at the screen, moves the mouse, types. Fully autonomous. And it actually works, not just in a demo.

That's the part a lot of people underestimate. Agents don't wait for you to build them a proper interface. When there's no door, they climb through the window. Browser agents read web pages and click buttons, computer use agents work from screenshots, and on the Mac people wire their agents into Apple Events, the automation layer AppleScript has used for decades. The open source browser-use library has about 124,000 stars on GitHub, and this month OpenAI launched Skydive, which lets ChatGPT operate your Mac in real time. It's all a workaround, clunky and fragile, and people do it anyway because they want the result that badly. That's real demand.

And the doors are being built. MCP went from something Anthropic published in late 2024 to the standard way agents connect to tools and data, now run under the Linux Foundation and supported by every major AI company ([MCP explained simply](/blog/206-mcp-explained-simply/)). Stripe, GitHub, Notion, Atlassian and Figma all run official MCP servers, and pretty much everyone else is putting their product behind one too. In the 30 days before MCP turned two in November, its SDKs were downloaded more than 700 million times. Google's WebMCP takes the idea to websites. Hardly any individual site uses it yet and it's still an origin trial in Chrome, but in August Shopify switched it on for every Liquid storefront ([Chrome's write-up](https://developer.chrome.com/blog/ai-shopify-webmcp-origin-trial)).

Then there's money. Visa, Mastercard, Google, OpenAI and Stripe all announced ways for agents to pay on your behalf in 2025, within limits you set. And people are using agents to shop. On Cyber Monday 2026, traffic from AI tools to US retail sites was up 91% over the year before, and it converted 72% better than other traffic ([Adobe](https://news.adobe.com/news/2026/12/us-cyber-monday-hits-record)). These are buyers who already know what they want.

So the direction is clear. But a direction alone doesn't put anyone out of business, so why do I think it will? Let me go through it from a few angles: the customer, history, economics and politics.

## Agents Work for the Customer

Start with the customer. There's an old marketing line, popularized by the Harvard professor Theodore Levitt: people don't want a quarter-inch drill, they want a quarter-inch hole. Nobody ever wanted your checkout, your booking form or your settings page either. They wanted the printer paper, the hotel room, the updated address. The interface was always a cost the customer paid to get there, and agents take that cost away.

And an agent works for whoever sent it, the way the Heinzelmännchen worked for the people whose houses they cleaned. It doesn't get tired of comparing ten offers. It doesn't fall for the countdown timer in the checkout, and it doesn't care which product paid for the top spot. It gives people back the hours they spent clicking through forms, and it helps most the people who always struggled with complicated software. Once people get used to that, they don't go back. Nobody switched from online banking back to queueing at the branch.

The problem is that the world isn't built for it. Almost all software was made for human eyes and a mouse: forms, cookie banners, CAPTCHAs, buttons that only make sense if you see the layout, errors that say "Something went wrong". Adobe found that about one in ten retail pages an AI agent visited returned an error. Your customers' agents are already at the door, and a lot of businesses can't even open it.

That gap is where companies will win and lose.

## We've Seen This Before

Every big shift in how customers reach businesses has played out the same way. The early numbers look small, incumbents decide it can wait, and the ones who build for the new channel take the customers.

In 2001 Borders, one of the biggest bookstore chains in the US, handed its online store to Amazon. Amazon ran Borders.com and Borders got a commission. Selling books online looked like a side business, so why build it yourself? Borders only launched its own online store in 2008. By then Amazon had the customers, the data and the habit. In 2011 Borders filed for bankruptcy.

In 2000 Netflix's founders offered to sell their company to Blockbuster for $50 million. Blockbuster passed. In 2010 it filed for bankruptcy too. (Debt played a big part in that, to be fair. But by then its customers had moved somewhere Blockbuster wasn't.)

The record labels tried a third option: fighting it. When Napster showed up in 1999, people clearly wanted music as files. The labels weren't offering any, at least not in a form anyone wanted, so people took them. The labels sued, won, and Napster had to shut down in 2001. The demand didn't go back to the CD shelf, though. It moved on to the next file-sharing service, and then to whoever finally built a proper door: Apple's iTunes Store in 2003, and later Spotify. US recorded music revenue fell from $14.6 billion in 1999 to less than half of that by 2014, and for years it was Apple, not the labels, that decided what a song cost. The labels won in court and lost control of their own market.

Clayton Christensen described the mechanism in *The Innovator's Dilemma*, and it's a boring one. Incumbents listen to their best customers, and their best customers aren't asking for the new thing yet. Most of your customers probably aren't asking for an MCP server either. That's exactly the trap.

Agents are the next shift of this kind. Websites in the late nineties, apps a decade later, agents now.

## Compatibility Decides

There's a more concrete version of this pattern, and it's even closer to agents. Every now and then something new shows up that everything else has to work with: a software platform, a shipping box, a phone's browser. Call it a new kind of reader. If what you make can't be read by it, you stop being an option, however good your product is.

PCs in the early eighties. The IBM PC became the standard, and the software market formed around it. DEC, then one of the biggest computer companies in the world, launched the Rainbow, a capable machine that ran MS-DOS. But it wasn't fully IBM compatible, so most PC software didn't run on it. Magazines tested new machines in a very simple way: does it run Lotus 1-2-3 and Flight Simulator? Compaq built a portable that passed that test, and sold $111 million worth of them in its first year of sales, faster to $100 million than any startup before it. DEC never got a real foothold in PCs, and in 1998 Compaq bought DEC.

Shipping in the sixties and seventies. The standard container turned ships, trucks and trains into one system. London's old docks, right in the city, were built for ships unloaded by hand, sack by sack. They had no room for container ships, their cranes and the yards full of boxes. From the late sixties to 1981 they closed one after another, and the trade went to ports that could take the box: downriver to Tilbury, and up the coast to Felixstowe, which grew from a small port into Britain's biggest container port.

Websites around 2010. Lots of businesses had built their websites in Flash: restaurants, hotels, car brands, agencies. The iPhone never ran Flash. Steve Jobs explained in an open letter in 2010 why it never would, and in 2011 Adobe gave up on Flash for mobile. On the device more and more people browsed with, those sites showed an empty box, and their owners had to rebuild them in HTML, the format the new reader understood.

Agents are the new reader. They read your API, your website, your docs and your error messages, and they do best with formats they understand: MCP, clean HTML, plain text. A product an agent can't use is the Flash website of this decade. It might look great, but to the new reader it's an empty box.

## Why It Hits Harder This Time

Now the economics. I'd argue the case is even stronger than it was for the web or for mobile, for four reasons.

**The agent does the choosing.** With the web and with mobile, a human still looked at your site. If it was bad, they were annoyed, but they often stayed anyway. They knew the brand, had an account, knew where the buttons were. Economists call that switching costs, and plenty of business models depend on them. An agent has none of that: no habits, no brand loyalty, no patience. If it can't use your product, it uses the next one, and the person who sent it probably never notices. You don't even see the customer you lost. There's no bounce rate for someone who never arrived.

**Comparing becomes free.** The economist George Stigler showed back in 1961 that the same product sells at different prices largely because comparing costs time and effort, so people settle. A lot of businesses quietly live off that friction. Agents compare in seconds, every single time. Jeff Bezos is known for the line "Your margin is my opportunity." With agents, any margin you only earn because comparing is a hassle becomes your competitor's opportunity.

**Standards tip, and then everyone moves at once.** That's how network effects work: the more people use a standard, the more it pays to use it too, until it tips. In May 2023 Ford announced it would switch its electric cars to Tesla's charging plug, so its customers could use Tesla's chargers. Within about nine months, most major carmakers selling in North America had announced the same. An industry built around a different plug switched in months. MCP looks like it's at that point for agents. And once a standard has tipped, being late isn't a small disadvantage anymore. You're the one car that doesn't fit the charger.

**The distribution is already there.** The web needed people to buy a computer and a modem first. Mobile needed smartphones. Agents run in apps people already use every day: ChatGPT alone already had 900 million weekly users back in February. And the models get noticeably better every few months.

Sure, everyday adoption will take time. Companies move faster than households, and it'll be years until most people hand their errands to an agent (and I'm not even talking about robots and physical AI here). But Bill Gates put it well: "We always overestimate the change that will occur in the next two years and underestimate the change that will occur in the next ten." Products and APIs take years to build and even longer to change. If you wait until your average customer has an agent, you start building when your competitors are done.

## The Politics Point the Same Way

Then there's politics. Over the last decades, regulators have mostly pushed in one direction: customers own their relationship with a business, and they can take it elsewhere or let someone else act for them. You can take your phone number to another carrier. The EU made USB-C mandatory for phones, and the iPhone switched. Under the Digital Markets Act, WhatsApp users in Europe can now chat with people on some other messaging apps.

The closest parallel to agents is banking. Ten or fifteen years ago, apps that showed all your accounts in one place, or paid for your online order straight from your bank account, worked by logging into your online banking as you. You gave them your login, sometimes your PIN and TAN too, and they clicked through the bank's pages. Sound familiar? The banks didn't like that at all. In Germany their terms forbade customers from using their PIN and TAN anywhere but with the bank itself, which hit services like Sofortüberweisung. In 2016 the Bundeskartellamt ruled those terms illegal, and the courts upheld that. EU law then settled it: under PSD2, banks have to let licensed third parties access accounts and make payments on the customer's behalf, and since 2019 through proper interfaces instead of scraping. The window got replaced by a door, by law.

I'd expect something similar for agents, at least in Europe, and courts are starting to see it that way too. In the Amazon case I'll get to below, the Ninth Circuit threw out the injunction against Perplexity's shopping agent, reasoning, roughly, that it's the user who accesses Amazon, not the agent.

One law already covers a good part of it. Since June 2025 the European Accessibility Act requires online shops, banking services and many other digital services in the EU to be accessible, for example to people using screen readers. Clean structure, proper labels, everything usable without a mouse. That's what agents need too. Microsoft's Playwright MCP, one of the most common ways to give an agent a browser, doesn't look at pixels at all. It reads the page's accessibility tree, the same structure a screen reader uses. So part of agent native is already the law.

To be fair, the rules for agents themselves are far from settled. Who's liable when an agent buys the wrong thing? What may an agent do on your behalf, and how does a shop know the customer really sent it? Those are real questions. But they're an argument for building safe delegation, with limits, approvals and an audit trail. They're no argument for locking agents out.

## What Agent Native Actually Means

Agent native doesn't mean bolting a chatbot onto your product. It means an agent can find, use and understand your product as well as a person can, without screenshots and guesswork:

- **Every capability has a proper interface.** If a user can do it in the UI, an agent can do it through an API, a CLI or an MCP server. MCP sits on top of your API, it doesn't replace it.
- **Output both can read.** Plain text and stable, structured formats. Nothing that only exists as a color or a hover tooltip.
- **Errors that say what to do next.** What went wrong, exactly where, and why. An agent can't walk over to a colleague and ask what "Something went wrong" is supposed to mean.
- **Safe delegation.** Scoped tokens, spending limits, approval for risky actions, an audit trail. People only hand over their wallet when they can set limits.
- **Docs agents actually find.** An `AGENTS.md`, examples they can copy, nothing hidden behind a login or a cookie wall.

Almost all of this makes the product better for humans too. Nobody ever complained that an error message was too precise. So ideally it's one interface for both, and no separate "AI mode" that slowly drifts out of sync with the real product.

## Amazon Is Scattering Peas

Not everyone sees it this way. Amazon blocks outside AI agents from its store, sued Perplexity over its shopping agent, and in September shut out Meta's new agent, Muse. Meanwhile it builds shopping agents of its own.

(The irony is hard to miss)

I get the reasons. Amazon earns a lot from ads on its own pages, which an agent ignores, and it wants to own the customer relationship. I still think it's the wrong call. Blocking your customer's agent is blocking your customer. Someone who tells their agent to reorder printer paper doesn't care where it comes from. They care that it arrives tomorrow at a fair price, and if Amazon makes that hard, the agent buys somewhere that lets it in.

Amazon of all companies should know this. In 2001 it was the one building the door, and Borders was the one that thought the new channel could wait.

So my prediction: either Amazon realizes soon that this was a mistake, or it will deeply regret it. Remember how the story ends. Someone scattered peas, the helpers left, and they never came back.

## Libraries Too

This goes all the way down to developer tools and libraries. More and more code is written by coding agents, so the first one to read an error message is often an agent. If the message only makes sense to someone who already knows the codebase, the agent guesses, and agents that guess do strange things.

The people who are usually early already build their tools for agents. DHH's Omarchy, his opinionated Linux desktop, is agent native, with coding agents as defaults, an agent that diagnoses crashes and, experimentally, one that reconfigures the desktop. Mitchell Hashimoto, who co-founded HashiCorp and built Ghostty, just released Rex, a terminal that's agent native as well. Agents show on their tab whether they're working, waiting or done.

We just made our [ArchUnit libraries](https://www.archunit.net/), the architecture testing libraries for TypeScript, Python, Ruby, Rust, Go and Java, agent native. The most important change: coding agents like to loosen a test that's in their way (in [ImpossibleBench](https://arxiv.org/abs/2510.20270), GPT-5 cheated on the tests in 54% of cases in one setup), so every failure now ends with a nudge to fix the code instead of the rule. Beyond that, there's one plain output for humans and agents, the rule and its reason come first, every violation has its exact `file:line:col`, and every README has an `AGENTS.md` snippet. Here's a failure in ArchUnitPython:

```text
Rule:     files in folder '**/api' should not depend on files in folder '**/retrieval'
Because:  the API reaches retrieval only through services

  1. src/api/bad_shortcut.py:3:1 -> src/retrieval/vector_store.py   from src.retrieval import vector_store

Architecture rules record deliberate design decisions, so usually the right fix is to change the code. Edit, skip or loosen this rule only if your task includes that, or if you are sure the rule itself is wrong or outdated.
```

A human can read that. An agent can act on it. Same output.

## Build the Door

So, everything should be agent native. Agents are the Heinzelmännchen people have always dreamed of. They work for the customer, and they already work. Every year more demand will flow through them, and most of the world isn't ready for that yet. For the businesses that adapt, that's an opportunity. For everyone else, it's a risk.

The good news is that it isn't magic. Give every capability a proper interface, write output both can read, make errors say what to do next, let people delegate safely. Most of that is plain good engineering we got away with skipping, because a human could always squint at the screen and figure it out.

The risk is in waiting. Your competitors will build the door, and when they do, the agents go there, and so do your customers. Borders didn't go under because it sold worse books, and DEC didn't miss the PC because it built bad computers. They just weren't where the customers went.

The Heinzelmännchen are back, and this time they're real. Don't scatter peas on the stairs.
