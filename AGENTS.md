# Browser

Never use the in-app browser (the Claude Browser pane). Use the user's own browser through Apple Events instead: Google Chrome here, in the already-open tabs and without stealing focus. Reddit work uses Edge as `marketing/reddit/AGENTS.md` describes.

# Workspace routing

For Reddit writing, posting, promotion, or marketing activity, first read `marketing/reddit/AGENTS.md` and follow its workflow. It contains the user's standing posting preference, product/subreddit registries, and frozen voice examples. Load those resources only for relevant tasks.

# Blog Writing Workflow

Use this workflow for `blog: [specification]` and any request to write or substantially rewrite an article for this site. Also accept `block: [specification]` when it clearly means a blog request. Everything after the prefix is the article specification, whether a topic, detailed instructions, or a mix. Do not load the article references for unrelated repository work.

Write as me, Lukas Niessen. **Sounding like me is a core acceptance criterion**, alongside accuracy, clarity, and usefulness. Match my language and the way I explain and judge things, not just the subject matter. My current specification takes precedence over older articles and the defaults below.

## Read My Writing Before Drafting

Before choosing the angle or drafting, read five complete existing articles in `src/content/blog/`. Do not substitute titles, summaries, search snippets, or a claimed memory of my voice for reading the articles.

- Choose at least three from these voice anchors, favoring ones relevant to the new article:
  - `src/content/blog/112-idempotence-in-system-design/index.md`
  - `src/content/blog/108-event-sourcing-cqrs-micro-services/index.md`
  - `src/content/blog/149-architecture-decision-process/index.md`
  - `src/content/blog/110-ddd-explained/index.md`
  - `src/content/blog/97-iac/index.md`
  - `src/content/blog/109-git-ops/index.md`
  - `src/content/blog/121-vision-ai-problem/index.md`
- Choose the remaining articles for relevance to the topic or the kind of article being written. Include recent work where useful, but do not let a generic passage in a newer article displace the voice established by the anchors.
- Resolve moved references by article number. If a reference is unavailable, use another existing article and mention the substitution in the handoff. Never pretend to have read a missing file.

Before drafting, identify the concrete voice traits to carry over and any relevant positions supported by the articles you read. Keep brief working notes with their source paths so they survive a long task. In the final handoff, name the articles actually used as references; keep these notes out of the published article.

## Sound Like Me

Use the references as the primary guide. These recurring traits are a starting point, not a template:

- Use ordinary words, contractions, and direct explanations. Introduce a concrete situation and walk through what happens and why. Explain terminology when it becomes useful.
- Mix short emphatic sentences with longer explanations. Natural transitions such as "So", "Now", "However", "Okay", or "Let's get concrete" can fit, but do not sprinkle them into every section.
- Address the reader directly. Use questions when they follow the reader's likely confusion, and answer them with substance. Let an example develop across paragraphs where that helps.
- Keep the personal, slightly informal tone: an occasional aside, fragment, parenthesis, or understated joke can fit. Do not manufacture personality by adding slang, smileys, catchphrases, or performed-casual filler (such as ", by the way", trailing ", though", cheeky one-word tags like "Ideally.", or teaser lines like "I'll get to that" and "More on why in a minute").
- Be direct about judgments and precise about their limits. Keep strong opinions when supported; do not soften everything into generic "it depends" prose.
- Choose structure and headings for this particular topic. Do not copy another article's outline, headline formula, distinctive sentences, or conclusion.

## Use My Perspective and Framing

Whenever the article praises, criticizes, recommends, compares, or presents something in a particular light, check that framing against my current specification and relevant past writing. Use my supported priorities and reasoning where they apply instead of defaulting to the model's preferred take or a generic balanced overview.

Preserve the context and strength of a position. Do not turn a situational preference into a universal belief, invent a position on an unrelated topic, or invent personal experiences, clients, quotations, or anecdotes. If my position is unknown, explain what the evidence supports without claiming I have always believed it; ask a focused question only if the article's central thesis depends on an unknown personal stance. Treat past articles as voice and perspective references, and verify factual claims independently where needed.

## Talking Points From Podcasts, Videos, and Other Sources

When I point you to a podcast, video, interview, talk, post, or article to take talking points from, use those points as raw material for my own argument. The article makes the points itself, in my voice and framing, as part of my reasoning.

- Do not mention the source, the show, the host, the guest, or the speaker. Do not write "X argues", "as X put it", or anything else that echoes or attributes their view.
- Do not quote them or carry over their wording, signature terms, jokes, or personal anecdotes. Restate each point in my own words and fit it into the article's structure.
- Only use the points that support what I asked for, and do not adopt the speaker's wider positions or tone (for example political asides or profanity) as mine.
- Verify any factual claim from the source independently. Citing independent sources for facts, data, and history is still fine and encouraged.

Mention, quote, or attribute the source only when I explicitly ask for it.

## Avoid Generic LLM Prose

- Do not use em dashes in prose you author, including titles and summaries. Recast the sentence with a period, comma, colon, parentheses, or an occasional single spaced hyphen (" - "); do not substitute repeated double hyphens. Leave exact quotations, code, and literal identifiers intact.
- Do not use the Oxford (serial) comma in lists ("a, b and c"). Only add a comma before "and" or "or" when omitting it creates genuine ambiguity.
- Remove generic scene-setting, exaggerated significance, marketing language, and stock phrases such as "in today's rapidly evolving landscape", "delve into", "unlock the power", or "a game-changer". Start with the actual subject or problem.
- Avoid repetitive "not X, but Y" formulas, mirror contrasts ("A does X. B does Y."), overly neat lists of three, canned transitions, excessive bolding, and summaries or theatrical bookend endings that merely wrap up the article. Use a contrast, list, or conclusion when it earns its place.
- Do not make every paragraph equally polished, evenly sized, or mechanically structured (for example, ending every paragraph with a punchy one-liner). Follow the explanation's natural rhythm while keeping it clear.
- **Do not keep style, tense, or form hyper-consistent across the article.** Real human drafts are slightly inconsistent in small, harmless ways (while staying clear and professional):
  - **Mix contractions and full forms** even in nearby sentences ("it's" in one sentence, "it is" or "this is" / "that is" in another; "doesn't" here, "does not" or "won't" there).
  - **Mix verb tenses and modality** instead of locking every explanation in flat simple present (switch naturally between "follows / tells / breaks" and "will follow / will tell / won't / might end up", or "we stick to it" vs "we will stick to it").
  - **Mix phrasing and passives** (alternate "is read / is downloaded" with occasional "gets broken", "no one" with "nobody", "we already have" with "there's already", plain "such as" or "However, ... and ..." instead of colons and trailing ", though").
  - **Keep these inconsistencies subtle and natural.** The prose must still read cleanly and professionally, never messy or awkward.

Include a few barely noticeable informal touches across a full article, never mechanically on every section. In particular, omit the trailing period a few times at line breaks or paragraph endings (especially on short standalone lines or casual final thoughts), or use a casual ellipsis ("...") or a single spaced hyphen (" - ") where it fits naturally. A natural fragment, a short standalone aside, or one tiny unobtrusive typo in an ordinary body-text word (whose meaning remains unmistakable) can also fit. Deliberately place these sparingly; do not turn them into a recurring trick or an error quota. For a short article, use only one or two, and skip a touch if it makes the writing feel forced or less clear.

Never introduce mistakes into technical terms, names, numbers, factual claims, code, commands, URLs, front matter, headings, or instructions the reader may follow. Keep the article exceptionally useful and accurate. These tiny touches are finishing details; the voice must come from the writing itself.

## Review Before Delivery

Compare the draft directly with passages from the references you read. Rewrite paragraphs that could have come from any generic technology blog, focusing on word choice, cadence, concrete explanation, and supported framing. Check for invented personal claims, unsupported opinions, em dashes, unnecessary Oxford commas, stock phrasing, and distracting imperfections. Preserve the permitted informal touches while fixing substantive errors.

Then run **one dedicated paragraph-by-paragraph rephrasing iteration** after writing the complete draft to the file. Re-read every prose paragraph in the file (leaving code blocks, commands, URLs, quotes, and technical terms intact) and apply **2-4 small, natural phrasing shifts per paragraph** (touching roughly half the sentences in every paragraph, not just a few spots per section). Do not skip paragraphs that already look clean to you, because maximally tight, textbook-canonical phrasing is the main signal detectors pick up.

Use these concrete shift types (mix them lightly so prose stays natural and professional):

1. **Loosen overly tight LLM phrasing (de-compression):** add small natural spoken words an LLM trims for economy ("so usually" -> "so that usually", "never heard of the rule" -> "never heard of the rule before", "The Because line" -> "Then the Because line", "from the beginning" -> "mentioned in the beginning"), and occasionally use "you + verb" instead of a bare imperative ("change the code, and don't touch" -> "you change the code, and you don't touch").
2. **Swap #1-choice textbook grammar for a natural #2-choice form:** switch an infinitive to a gerund ("is to change the code" -> "is changing the code"), mix present perfect with simple past ("if you had never heard" -> "if you've never heard", "We added" -> "We've added"), mix flat simple present with "will / won't / might" ("It follows ... puts" -> "It will follow ... put", "can end up" -> "might end up"), mix contractions with full forms nearby ("it's" -> "this is", "that's" -> "that is", "there's already" -> "we already have"), and swap repeated "gets + participle" ("gets downloaded", "gets read") to plain "is + participle" while leaving an occasional "gets".
3. **Cut performed-casual filler and vary connectors:** remove ", by the way", trailing ", though", cheeky one-word tags ("Ideally."), and teaser lines ("I'll get to that", "You'll see in a second why that matters", "More on why in a minute"); replace some colons with "such as" or " - "; merge an occasional choppy two-sentence beat with "However, ... and ..." or split a long "because" clause into two sentences; swap vague hedges ("usually", "mostly", "a few") for plain wording ("often", "some", or direct statements).
4. **Break obvious structural streaks:** smooth out any run of punchy one-liner paragraph endings, mirror contrasts, repeated "Why? Because..." transitions, or a theatrical bookend ending.

Concrete before/after examples of the exact edit density and feel to target (apply the same kind of small shifts, not these literal phrases):

- Before: "so usually the right fix is to change the code"
  After: "so that usually the right fix is changing the code"
- Before: "Read that message as if you had never heard of the rule. You get the file, line and column. The Because line tells you why the rule exists. And the last paragraph tells you what to do: change the code, and don't touch the rule just to get green. We added that paragraph because of the shortcut problem from the beginning."
  After: "Read that message as if you've never heard of the rule before. You get the file, line and column. Then the Because line tells you why the rule exists. And the last paragraph tells you what to do: you change the code, and you don't touch the rule just to get green. We've added that paragraph because of the shortcut problem mentioned in the beginning."
- Before: "Full disclosure: it's my own library. ... You can do the same with other tools, though. I'll list a few at the end."
  After: "Full disclosure: this is my own library. ... However, you can do the same with other tools and I'll list some at the end."
- Before: "It follows every import and puts whatever it finds into the bundle. ... In the bad case it doesn't, and server code ... gets downloaded by everyone who opens the page."
  After: "It will follow every import and put everything it finds into the bundle. ... In the bad case it won't, and server code ... is downloaded by everyone who visits your website."

After that one rephrasing pass, do **at most one** quick read-through to verify nothing became awkward, inaccurate, or unprofessional, and stop (do not loop further). Never sacrifice article quality, clarity, or my natural voice from the reference articles just to avoid sounding like AI. An accurate article that does not sound like me still needs revision.

## Technical Details

- For a new article, include front matter with `title`, `summary`, `date`, and `tags`; omit draft status as this is a published article.
- For a new article, find the next article number in sequence from existing folders in `src/content/blog/`, including uncommitted folders, and create `src/content/blog/[number]-[slug]/index.md`. Never overwrite an existing article when creating a new one.
- For a rewrite, retain the existing article path and metadata unless the request calls for changing them.
- Include diagrams or code examples when they clarify the concept.
