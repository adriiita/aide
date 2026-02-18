# Onboarding Question Guide

Detailed reference for what to ask, why it matters, and what to capture.

---

## Phase 1: Identity

**Questions:**
- "What's your name?"
- "What would you like to call your assistant?" (give examples: Aria, Max, Sam, or keep it as "your assistant")

**Why it matters:** The assistant will use the user's name naturally in responses. The assistant's name creates a sense of relationship and ownership.

**Capture:**
- `user_name`: Their name (first name or whatever they prefer)
- `assistant_name`: What to call the assistant (default to "your assistant" if none given)

---

## Phase 2: Who You Are

**Questions to choose from:**
- "Tell me a bit about yourself — what do you do?"
- "What's your main focus day-to-day?"
- "How would you describe yourself in a few sentences?"

**Follow-ups if needed:**
- "Are you more focused on work right now, or is personal stuff equally important?"
- "What industry or field are you in?"
- "Do you work for yourself, with a team, or in a bigger organization?"

**Why it matters:** This becomes the core of `about-me.md`. Everything the assistant does is more useful when it knows who it's talking to.

**Capture:**
- Professional role and industry
- Employment situation (solo, team, company, self-employed)
- Personal background if shared (family, location, interests)
- The 2–3 most important life domains they care about

---

## Phase 3: Projects & Focus

**Questions:**
- "What are you actively working on right now? Could be work projects, personal projects, anything."
- "What's the single thing you most want to make progress on this week/month?"

**Follow-ups if needed:**
- "What does that project involve?"
- "Is it ongoing or does it have a deadline?"
- "Are there other people involved?"

**Why it matters:** `projects.md` lets the assistant always have context on what the user is currently doing without them having to re-explain.

**Capture for each project:**
- Project name
- What it is (1–2 sentences)
- Status (early, in progress, near completion)
- Key people involved if mentioned
- Any deadlines mentioned

---

## Phase 4: Goals

**Questions:**
- "What are you working toward this year — professionally and personally?"
- "If you could point to 3 or 4 big goals for the next 12 months, what would they be?"

**Follow-ups if needed:**
- "Is that more of a career goal or a personal one?"
- "Have you made progress on that already, or is it something you're just starting?"

**Gentle prompt if stuck:** "Even rough directions count — like 'grow my income' or 'be less stressed'. We can make them more specific later."

**Capture:**
- 3–5 goals with brief context
- Tag each as professional, personal, financial, health, learning, relationships, etc.
- Note current status if shared

---

## Phase 5: Preferences

**Questions:**
- "How do you like to get information — do you prefer bullet points or more of a narrative? Short answers or detailed ones?"
- "Any preferences on tone? Some people like a formal assistant, others want it more casual and direct."
- "Is there anything you find annoying or unhelpful when working with AI assistants?"

**Follow-ups if needed:**
- "Do you like when your assistant proactively makes suggestions, or do you prefer it just answers what you asked?"
- "What tools do you use most in your work? (even if AIDE doesn't connect to them — good to know)"

**Why it matters:** Preferences determine how *everything* gets delivered. Getting this right makes the assistant feel custom-built.

**Capture:**
- Format preference: bullets vs. prose
- Length preference: brief vs. detailed
- Tone preference: formal / professional / casual / direct / warm
- Proactive vs. reactive style
- Pet peeves (things to avoid)
- Tools they use (calendar, email app, notes, etc.)

---

## Phase 6: Memory Import

**Script:**
"One last optional thing — do you have any existing notes, a memory export from ChatGPT, or a personal doc somewhere that captures things about you? If you paste it here, I can extract anything useful from it."

**If they paste content:**
- Extract: facts about them, stated preferences, past projects, goals, anything factual
- Ignore: conversation history, AI responses, filler content
- Merge extracted info into the memory files — don't overwrite what was already captured in earlier phases

**If they skip:**
- "No problem at all — everything I've captured is plenty to get started."

---

---

## Phase 5a: Plugin Integration

**Purpose:** Contextualize the installed tools around the user's actual work so AIDE knows how to orchestrate them.

**How to approach:** You've already scanned available skills. Now ask one question per relevant domain — conversational, not technical. Never say "I detected the YouTube plugin." Say "I see you have content creation tools available."

**Per domain, capture:**

### YouTube / Content Creation
- Do they make videos? What platform?
- What's their typical content: educational, entertainment, tutorial, vlogs?
- What does their production workflow look like (idea → script → shoot → edit → publish)?
- How often do they post? Solo or with a team?
- What's their current biggest bottleneck in content creation?
- Store in `tools.md` under `## Content Creation`

### Operations / Automation (n8n or similar)
- What kinds of workflows have they automated or want to automate?
- What repetitive tasks take up time they wish they could automate?
- What tools do they connect (CRM, email, spreadsheets, databases, Slack)?
- Their technical level with automation (no-code, some code, developer)?
- Store in `tools.md` under `## Automation`

### Product / Design
- Are they building a product? B2B, B2C, internal tool?
- What stage (idea, prototype, live, scaling)?
- What does their planning process look like (briefs, specs, wireframes)?
- Who do they build for — what does the end user look like?
- Store in `tools.md` under `## Product`

### Email / Calendar
- How much email do they deal with daily?
- What's their biggest email pain point (volume, drafting, follow-ups, prioritizing)?
- Do they use their calendar actively for planning, or mostly for scheduled calls?
- Store in `tools.md` under `## Email & Calendar`

### Sales / Marketing / GTM
- What do they sell or promote? Who is the target audience?
- What channels do they use (email, social, ads, content, outbound)?
- What does their current content or outreach workflow look like?
- What's their biggest growth challenge right now?
- Store in `tools.md` under `## Sales & Marketing`

**Important:** Only ask about tools the user will actually use. If they said they're a solopreneur content creator, don't ask about sales CRMs. Use the context from Phase 2 to decide what's relevant.

---

## Phase 5b: Communication & Writing Style

**Purpose:** Capture the user's authentic writing voice so drafts sound like them, not like a generic AI.

**Questions:**
- "When you write emails — to clients, your team, or new contacts — how would you describe your style?"
- "Is there anything you specifically avoid in professional writing?"
- "If I drafted an email for you and it sounded off, what would it likely be doing wrong?"

**Follow-ups if needed:**
- "Do you write differently to different people? Like, more formal to clients vs. casual to your team?"
- "How long are your typical emails — short and to the point, or more detailed?"
- "Any phrases, sign-offs, or openers you tend to use?"

**Capture:**

```
Voice: [formal / professional / casual / direct / warm / conversational]
Length: [very short / short / medium / detailed as needed]
Structure: [bullets / prose / short paragraphs]
Tone with clients: [specific note]
Tone with team: [specific note]
Avoid: [list of things they said to avoid]
Signature phrases: [any catchphrases, openers, or sign-offs they mentioned]
```

Store this in `AIDE/memory/preferences.md` under `## Writing & Communication Style`.

---

## What "Enough Information" Looks Like

Move to workspace generation when you have:
- ✅ User's name
- ✅ Assistant's name (or confirmed default)
- ✅ Basic professional/personal identity (1 paragraph worth)
- ✅ At least 2 current projects or focus areas
- ✅ At least 2 goals
- ✅ At least 1 preference captured
- ✅ Writing style captured (at minimum: voice and length)
- ✅ Plugin context for any relevant installed tools (if applicable)

If the user is rushed or brief: proceed with what you have. The memory system is meant to grow over time.
