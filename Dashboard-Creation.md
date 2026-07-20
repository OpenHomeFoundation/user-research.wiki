Researcher: Laura | Supervisor: Annika | Synthesized: June 2026

# **Research Overview**

Methodology: 

* Moderated usability tests  
* Participants shared their screen and were asked to narrate their experience in real time.

Participants: 8 (P1–P8). Mix of gender, age, nationality within the European Union (EU), and Home Assistant experience levels. All share: some smart home familiarity, not the primary Home Assistant admin in their home, and no prior experience creating a dashboard.

We ran 2 pilots \- P0 and P1 \- P1 results were solid enough that we kept the methodology unchanged, so the results were added to the final pool.

Research questions:  
RQ1: Can new users successfully build a dashboard using the current editor?  
RQ2: Where in the flow do they get stuck, and why?  
RQ3: What mental models do users bring, and where do they clash with the User Interface (UI)?

Tasks tested:  
T1: Create a Living Room dashboard  
T2: Add tile cards for: Ceiling light, Floor lamp, AC, Window cover, Media player  
T3:Configure the dashboard heading (title block)  
T4: Rearrange sections (2/3 – 1/3 layout)

# **KEY FINDINGS**

Findings are ordered by severity (frequency of reports and the impact it has if lost/done wrong). Frequency \= how many of the 8 participants encountered this. Impact \= severity of effect on task completion and confidence.

## FINDING 1: "Features" is invisible — users cannot find how to customize cards

## *Frequency: 8/8 | Impact: Critical | Confidence: High*

Every single participant failed to independently find the "Features" tab when asked to add brightness control or other customizations to a card. The tab is visually buried under other tabs (Interactions, Visibility, Layout), and users systematically searched everywhere else first.

**Observed pattern: Users opened the card editor and scanned the tabs. They tried Actions, Interactions, Content, and Visibility before reaching Features — or gave up and asked for guidance. Once pointed to Features, most had an "aha" moment and proceeded confidently**.

Supporting evidence:  
Even when the error rate on the tasks relating to “Features” (add brightness, add AC controls) was low, median hints ≥ 1\. Users don't make many errors once they're in the right place — they just never find “Features” independently. The entry point to “Features” has no clear signifier — users don't know it exists or that it's interactive, which is why the researcher reliably had to intervene." The researcher reliably had to intervene (times in detail in [the time completion analysis](https://docs.google.com/document/d/16nvyXrmys_j_q6co9ThGmU5K6x5ygLuLha1BJ6BJ5eQ)).

\- P1: Got lost in “Actions”, “Interactions” and “Features” — they felt all the same thing verbally.   
\- P3: Can't find brightness — “Features” is very hidden  
\- P4: Didn't find “Features”. Clicked around every single dropdown and tab.  
\- P5 needed to be verbally directed out of “Interactions” ("It's outside Interactions.")  
\- P6: Goes to “Interactions”, “Context”, and last of all, “Features”. Scrolls around without finding it.  
\- P7 went to “Interactions” first, was redirected, and still took time to find it: "Hey, here it is\!" (relief when found)  
\- P8: They click a lot around in “Interactions”, “Content”, etc. All the clicks and interactions make them lost.

Why it happens: The label "Features" does not communicate "this is where you add controls." Users intuitively expect customization under "Interactions" (something to interact with) or "Content." 

Opportunity: Rename and/or visually promote the” Features” tab. Consider surfacing the most common feature additions (brightness for lights, play/pause for media) as inline suggestions directly on the card rather than buried in a tab.

## FINDING 2: Markdown in the title block is a universal blocker

## *Frequency: 8/8 | Impact: Critical | Confidence: High*

Every participant was blocked by the presence of raw markdown in the title/heading configuration. None had prior markdown experience, and the syntax — especially the {{ user }} template variable — was opaque and intimidating.

**Observed pattern: Participants opened the title card, saw the markdown block, and either froze, panicked, or immediately asked for help. Several expressed they wouldn't touch it for fear of breaking something. Two participants actually broke the markdown on their first try and had to close without saving.**

Supporting evidence:

Users made the most mistakes (a median of 3\) in facing the title card, and having a pretty impressive time range for such a small task request: “add title to this card”. Some users got to spend almost 4min on this, and the average is over 2min [the time completion analysis](https://docs.google.com/document/d/16nvyXrmys_j_q6co9ThGmU5K6x5ygLuLha1BJ6BJ5eQ)).

\- P1: "It is too complex to change text."   
\- P2: Completely lost in markdown. Had to be guided.   
\- P3: "I don't know markdown.” Instant pushback.   
\- P4: "Template variable is unknown — instead of helping, adds to the confusion."  
\- P5: "I have no idea what I'm doing in this Title card."   
\- P5 broke the markdown on the first try, had to close and reopen.  
\- P6: "This is too technical." — verbalized several times   
\- P6 accidentally opened Show Code and said "not for me."  
\- P8: Doesn't even know where to start. Lots of long silences. 

Why it happens: Markdown is a developer/power-user convention. It offers flexibility but requires prior knowledge. The template variable placeholder ({{ user }}) adds a second layer of confusion. There is no plain-text editing fallback.

Opportunity: Introduce a simple WYSIWYG or structured title editor as the default. Markdown (or Show Code) should be an advanced/escape hatch option, not the first thing a new user sees.

## FINDING 3: "By Card" browsing fails all users — "By Entity" is the only path that works

## *Frequency: 8/8 | Impact: Critical | Confidence: High*

Every participant either failed with "By Card" first, or skipped it entirely. "By Card" is organized by card type (“Tile”, “Button”, “Entity”), not by device name. Users searching for "lamp," "AC," or "ceiling light" find nothing and give up. By contrast, once any participant discovered "By Entity," they used it exclusively and praised it.

**Observed pattern: Participants instinctively searched by what they knew — their device names. The card browser doesn't support this. "By Entity" is the path that matches the user's mental model, but it is positioned as a secondary option.**

**Their pattern was:** 

- **Searched for device they wanted to add**  
- **Once found it, saw how it would be displayed**


Supporting evidence:

The first tile card they added (Add Ceiling lights) was the one with the most median errors (3) in the whole process, due to the inexistence of a mental model to find the right card (times in detail in [the time completion analysis](https://docs.google.com/document/d/16nvyXrmys_j_q6co9ThGmU5K6x5ygLuLha1BJ6BJ5eQ)).

\- P1: Typed "Ceiling lights" in the card picker, scrolled and missed it — friction throughout.  
\- P2: Typed "ceiling light" in the main search box — found nothing. Eventually landed on By Entity. "By Entity selection always seems to work."  
\- P3: The only participant who went straight to By Entity — already had HA context. Zero friction on card creation.  
\- P4: Tried the main card selection, found no useful option.  
\- P5: Searched "lamp" — nothing. Searched "AC" alphabetically — nothing. Searched "AC" — nothing. Eventually By Entity. "I will add every possible feature there."  
\- P6: "Seeing the list of cards and not being able to find anything is confusing." — landed on By Entity by elimination.  
\- P7: Tried the search field for "ceiling light" — explicitly noted it only searches card types, not devices.  
\- P8: "Can't find the card in the Search by card section." Spent a lot of time scrolling.

After discovering By Entity:  
\- P2: "I'm going back to By Entity selection because that always seems to work."   
\- P5: Used By Entity smoothly for every card after the first.  
\- P6: "Process of creating a card is now seamless." — from card 3 onward.  
\- P8: "This was much much easier."   
\- P8: "This is way easier now that I know." 

Why it happens: "By Card" assumes users know HA's card taxonomy. New users think in terms of their devices. The two mental models are incompatible, and the UI currently defaults to the wrong one.

Opportunity: **Make "By Entity" the default view in the card creation dialog.** "By Card" should be repositioned as an advanced/secondary tab for users who already know HA card types. This is a low-effort, high-impact change.

## FINDING 4: "Interactions" is consistently confused with "Features" — the label misleads

## *Frequency: 7/8 | Impact: High | Confidence: High*

The "Interactions" tab is widely misinterpreted. Most participants expected that when they clicked on “interactions”, there would be the place where they add features and controls — because "interactions" semantically means "things to interact with." When they opened it and found something different, they were disoriented.

The path was

- Asked to add Brightness on a light  
- They opened Interactions looking for it.

Supporting evidence:

Same as before, this is supported in the data by the median errors (3) and the average time (almost 6min) that takes to achieve the first cards [the time completion analysis](https://docs.google.com/document/d/16nvyXrmys_j_q6co9ThGmU5K6x5ygLuLha1BJ6BJ5eQ)).

\- P4: "Not sure what 'Interactions' does in card context — sounds very similar to ‘Features’ and ‘Content’."   
\- P5: "I assume Interactions is where I change things."  
\- P5: Keeps returning to “Interactions” expecting features to appear even after being shown “Features”.  
\- P7: Goes into "Interactions" thinking that is the place to add features  
\- P7: "I would need to test it out to understand what it does."

Note: Even after completing the study, P5 clicked on Interactions one more time "for curiosity" and still expected features to appear.

Opportunity: Audit the labels "Interactions" and “Features”  against what the tabs actually do. If it controls tap/hold behaviors, rename it to something that communicates this — e.g., "Tap behavior," "On press," or "Controls." The current name creates a persistent false expectation. But also position might be important \- general UX audit of these components is needed.

## FINDING 5: The initial entry point to add a card consistently misdirects users

## *Frequency: 6/8 | Impact: High | Confidence: High*

When presented with an empty dashboard and asked to add a card, most participants did not go to "Add card" first. Instead they navigated to "Add title," "Add section," or started exploring the Views/Tab configuration.

Observed pattern:  
\- P1: Added a section, then added a card (extra step).  
\- P2: Went straight into Title card, spent time on Badges before finding "add card."  
\- P4: Clicked Add section instead of Add card.  
\- P5: Went to Add title, then added a heading for "Kitchen" as an organizing step — got lost.  
\- P6: Went straight into Title, confused "Title" with the title card.  
\- P7: Started editing the View configuration in tabs before finding where to add a card.

Why it happens: The empty dashboard surface presents multiple "add" actions simultaneously. Users without a clear mental model of cards vs. sections vs. titles will try the most visible or most familiar-sounding option first. "Add card" is not visually or semantically dominant.

Opportunity: For a first-time or empty dashboard, consider a more guided entry to the main action in this interface (=add card) — e.g., a prominent "Add your first card" CTA, or a simplified mode that hides structural options (sections, titles) until a card exists. Reduce the number of choices visible simultaneously….. Or even colors.

## FINDING 6: The "More Info" popover is mistaken for a configuration screen

## *Frequency: 4/8 | Impact: High | Confidence: High*

When browsing entities to add a card, clicking on the entity name (instead of its checkbox) opens a "More Info" panel. Four participants triggered this accidentally and believed they were in a card configuration screen. They tried to configure their card there, made actual changes to the live device state, and couldn't understand why their card editor wasn't reflecting changes.

Supporting evidence:  
The data didn’t show this in insight since its scattered throughout the tasks, but the users that fell in this error (4/8) added contextual wrong information that probably affected their following timings.

\- P1: Clicked entity instead of checkbox, lost in edit mode.  
\- P2: "Thought the changes they made were made at an editor capacity (to set defaults) — no idea they were changing the actual status of their light in real life."  
\- P6: Clicks "more info" by mistake, thinks it is a customization screen. Thought the "X" would cancel changes made.  
\- P7: "Looks like this is configured already." When directed to checkbox, found it.

This is a potential real-world risk: users unknowingly change live device state while trying to configure a dashboard card.

Opportunity: Avoid opening the More Info dialog when in edit mode. Consider a different visual treatment for the entity picker in edit mode vs. live mode, or add a clear label/warning when More Info is opened from within the editor.

## FINDING 7: Technical terminology creates friction throughout the experience

## *Frequency: 5/8 | Impact: Medium | Confidence: High*

Several HA-specific or technical terms consistently confused participants: HVAC, media player, entity (vs device), template variable, Show Code. Users either didn't know what the term meant, misapplied it, or were put off by it.

Key friction points:  
\- "HVAC": P4 ("I don't know what HVAC is"), P6 (understood once seeing icons), P7 ("hey, this \[HVAC controls edit mode\] is a lot").  
\- "Media player": P4 ("if this is my TV, why not just call it TV?"), P1 (cast icon not recognized as media player).  
\- "Entity" vs "Device": P2 (not sure what Devices and Entities mean), P3 (confused by card representing entity but presented as device).  
\- "Template variable" (markdown placeholder): P4 ("instead of helping, adds to the confusion").  
\- "Interactions": covered in Finding 4\.  
\- General: P4's closing feedback — "There is a lot of technical language."

Opportunity: Audit visible labels for user-facing understandability from a UX copywriting perspective \- involving the copywriting team. Where HA uses technical naming for internal reasons, aim for plain-language descriptions or tooltips. For example, For HVAC, consider showing the common name (Air Conditioner / Climate) alongside the technical term. For entity picker, the distinction between entity and device needs user-friendly explanation, etc. 

## FINDING 8: Section and card layout controls are confusing and unpredictable

## *Frequency: 5/8 | Impact: Medium | Confidence: High*

The section sizing control (1, 2, 3 columns / 1/3, 2/3) was widely misunderstood. Participants interpreted the numbers as percentages, widths, or counts — and the visual result after setting a value rarely matched expectations. Additionally, the difference between the edit-mode preview and the final saved result surprised several participants.

Supporting evidence:  
This tasks clusters tightly (1m58s – 3m35s) with median 1 error and 0 hints. Everyone finds the section width setting and figures it out through trial and error. The confusion is conceptual (what does the number "2" mean?), not navigational. [the time completion analysis](https://docs.google.com/document/d/16nvyXrmys_j_q6co9ThGmU5K6x5ygLuLha1BJ6BJ5eQ)).

\- "Setting the section bar to 2/3 didn't provide 2/3 visibility, but 1/2." (P1)  
\- "Visibility 1–4 sections didn't match expectations." (P4)  
\- "Found the 1/3–2/3 means putting it in 2, which made no sense." (P4, P5, P7)  
\- "When organizing — the 'new section' that appears doesn't match reality." (P5)  
\- "Section changes in width broke the layout of the dashboard." (P3)  
\- "The first preview inside the card is one thing, the preview of the card in the dashboard on edit mode is another, and the end result once saved is another." (P7)  
\- "Height — this doesn't change anything besides more empty space." (P7)  
\- P3: "Card layout — vertical was also surprising."  
\- P2: "Height layout is messy and doesn't create good outcomes."

Opportunity: Replace or supplement the numeric column input with a visual representation (e.g., a small preview grid showing how the section will look). The three-state preview inconsistency (in-card editor vs. dashboard edit mode vs. saved) needs to be reduced — ideally to a single live preview.

## FINDING 9: Strong learning effect — users improve rapidly across tasks

## *Frequency: 6/8 | Impact: Medium | Confidence: High*

Despite high early friction, most participants improved significantly by the 3rd or 4th card. The "By Entity" path became their default. Card creation time dropped noticeably. Participants expressed growing confidence.

Supporting evidence:  
Pattern learning is visible in the data. Window cover (\#6) and Floor lamp (\#3), which come after users have done 2–4 cards already, drop to 0 median errors and 0 hints. The by-entity path becomes fluent after repetition — suggesting the core issue is discoverability on first encounter, not the interaction itself (times in detail in [the time completion analysis](https://docs.google.com/document/d/16nvyXrmys_j_q6co9ThGmU5K6x5ygLuLha1BJ6BJ5eQ)).

\- "Took me a bit on the start but I really like it now." (P2)  
\- "This was much much easier." (P8, after discovering By Entity)  
\- "This is way easier now that I know." (P7)  
\- "Process of creating a card is now seamless." — noted for P6 on cards 4 and 5\.  
\- P5: After heavily guided first card, navigated independently from Floor lamp onward.  
\- P3: All OK, no frictions on Floor lamp after learning the pattern from Ceiling light.

The implication is double-edged: the product is learnable, but the initial experience is a significant barrier. Users who push through the first card tend to succeed. Users who don't get that far may give up.

Opportunity: The first card creation is the critical moment. Onboarding guidance, tooltips, or a simplified first-card flow could dramatically improve the experience for all users — and likely improve retention. Consider a "create your first card" guided flow that teaches the pattern once, then steps back.

## FINDING 10: The "Show Code" editor is a trap with no escape

## *Frequency: 2/8 | Impact: Medium | Confidence: Medium*

Two participants accidentally clicked "Show Code Editor" and found themselves looking at raw YAML with no back button. Both had to close the dialog entirely (they did it on their own), start over, losing progress and being frustrated.

Supporting evidence:  
\- The number of people that had this issue is small (only 2\) but it has a level of severity (having to start over) that makes it worth mentioning as an insight).If the participants had not been guided and were on their own, this would have probably ended in a dropout of the process.  
\- P2: "Mistakenly clicked on 'Show code editor' — has no back button."  
\- P7: "Clicks in Show Code by mistake and has to close it and start again."

Opportunity: Find a way to avoid a rabbithole once in Show code. Some options are a “close” button, a "Back to visual editor" button in the code editor view, etc. This is a low-cost fix with high value — currently it functions as a trap for users who don't know what YAML is.

# **General insights**

## Positive signals

Not everything was friction. Several moments of genuine delight or smooth experience were observed:

\- Drag & drop rearranging: P4 found drag & drop immediately. P7 found it easily. Most participants who reached this step liked it.  
\- By Entity path: Once discovered, universally praised and reused. "Much much easier." The underlying capability is valued — the discoverability is the problem.  
\- Visual preview of cards: P7 appreciated real-time visual feedback while editing icons/colors: "It's nice — it shows how it looks to the right."  
\- Tile card suggestion after entity selection: P1 and P2 had "aha" moments when the system suggested the right card after entity selection.  
\- Color and personalization: P6 and P7 both expressed delight at color customization. "I would spend more time customizing emojis and colors." (P6)  
\- P7's overall reaction: "In my home, I would explore and click a lot of stuff, this seems fun."

## Users display different behavioral tendencies

I recognized two distinct behavioral profiles. **HA experience level alone did not predict success — mindset was the stronger predictor.**

The set of users is very small, so this are not fully validated profiles, but tendencies I detected on the analysis that are worth mentioning for consideration:

TYPE A — The Explorer (P7, P6)  
Profile tendency: Approaches new tools with curiosity, willing to click around, not afraid to break things. May not understand what they're doing but enjoys the process.  
Behavior: Tries everything. Makes mistakes but recovers. Stays engaged.  
Pain points: Still find a block when facing markdown. Confused by layout inconsistencies. "This is a lot."  
What they need: Room to explore safely. Fewer dead ends (code editor trap, More Info popover). Better previews.

TYPE B — The Achiever (P5, P7, P4)  
Profile: Knows what they want to achieve. Expects the UI to help them find the path. Gets frustrated when the path is unclear.  
Behavior: Searches for what they need (searches for "lamp," "AC" by name). Gives up on browsing when search fails. Asks "why is this not obvious?"  
Pain points: "By card" search fails them. Technical labels confuse them. Markdown is a wall. Layout controls don't behave as expected.  
What they need: Better search/discovery. Plain-language labels. Predictable layout behavior.

Note: Low-confidence users (P6) span both segments depending on task. Once they learned the pattern, they were effective — but their low confidence amplified every friction point emotionally.
