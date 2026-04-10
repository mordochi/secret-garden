# 🌿 Product Spec — “Secret Garden” Messaging Experience

## 1. Overview

**Secret Garden** is an emotional expression product that allows users to write messages and choose between two distinct paths:

1. **Send to Someone (Connection)**
2. **Bury in the Garden (Release)**

The product is designed not just as a messaging tool, but as an **emotional processing space**.

---

## 2. Product Philosophy

The core design principle:

> Users don’t always need a response — they need to feel that their emotions have been acknowledged and released.

### Two Modes of Expression

| Mode | Purpose | Psychological Outcome |
|------|--------|----------------------|
| ✉️ Send | Be seen / possibly responded to | Connection |
| 🌱 Bury | Let go without being seen | Release |

---

## 3. User Flow

### 3.1 Entry

- User lands on writing interface
- Prompt (optional):  
  _“What would you like to say?”_

---

### 3.2 Writing State

- Free text input (no strict limits, but reasonable max length e.g. 2000 chars)
- Minimal UI to reduce pressure
- Autosave required

---

### 3.3 Pre-Send Decision

After writing, user is presented with two options:

---

#### ✉️ Option A: “Send to Me”

**Description:**
> “This message will be read. If there are thoughts to share, a reply may be sent.”

**System Behavior:**
- Message is sent to backend
- Stored securely
- Eligible for response (manual or system-defined)

---

#### 🌱 Option B: “Bury in the Garden”

**Description:**
> “This message will not be read. It will be quietly kept here, like something you’ve put down.”

**Key UX Principles:**
- No expectation of response
- Clear boundary: not read, not revisited
- Framed as an act of release

---

## 4. Bury Flow (Critical Experience)

### 4.1 Submission Behavior

When user clicks “Bury”:

#### Step 1 — Transition (Ritual Moment)
- The message visually:
  - fades out OR
  - sinks downward (like into soil)

#### Step 2 — Stillness Pause
- UI pauses for ~1–2 seconds
- No abrupt navigation

#### Step 3 — Closure Message

Display one of the following (or randomized):

- “It’s no longer in your hands.”
- “This has been gently put down.”
- “It will stay here, and won’t follow you anymore.”
- “It’s been released.”

👉 Tone requirements:
- Neutral
- Non-judgmental
- No advice
- No over-comforting

#### Step 4 — Exit
- Return to garden/home screen

---

### 4.2 Garden Presence (Optional, Non-Intrusive)

- Each buried message may:
  - increment a subtle visual element (e.g. +1 leaf, light, particle)
- Must NOT:
  - reveal content
  - allow interaction
  - gamify excessively

---

## 5. Data & Backend Design

### 5.1 Bury Mode (Primary Recommendation)

#### Default Implementation:

- Message is **NOT stored in database**
- Flow is handled entirely in frontend:
  - input → animation → discard

#### Backend:
- Only store **anonymous aggregate metrics**, e.g.:
  - total buried messages count
  - daily counts

---

### 5.2 Optional Advanced Mode (Not Default)

If needed:

- Temporary storage (TTL-based auto deletion)
- No UI access
- No retrieval APIs
- Strong encryption if stored

---

### 5.3 Send Mode

- Message stored in database
- Linked to:
  - anonymous user ID or session ID
- Flagged as:
  - `status: unread / read / responded`

---

## 6. No-Code / Retrieval Policy

### For “Bury”:

- ❌ No retrieval code
- ❌ No history
- ❌ No “view past messages”

Optional (low emphasis):
- Small opt-in:  
  _“Save a reference code if you may want to revisit”_  
  (not recommended as default)

---

## 7. UX Principles

### 7.1 Avoid Emptiness

To prevent users from feeling:
> “I just pressed a button and nothing happened”

Ensure:

1. **Action is visible** (animation)
2. **State changes** (message disappears)
3. **Acknowledgment exists** (closing text)

---

### 7.2 Emotional Design Rules

- No pressure to perform (no likes, no metrics)
- No forced positivity
- No artificial rewards
- No fake interaction

---

### 7.3 Tone Guidelines

- Quiet
- Grounded
- Slightly poetic but simple
- Never dramatic or exaggerated

---

## 8. Edge Cases

### 8.1 User expects response from Bury

Mitigation:
- Clear copy before submission:
  - “This message will not be read”

---

### 8.2 User regrets burying

Design stance:
- No recovery → reinforces “letting go”
- Product must communicate this implicitly through tone

---

### 8.3 User writes harmful content

- Since not stored:
  - no moderation needed for Bury mode
- For Send mode:
  - apply moderation / filtering if required

---

## 9. Metrics

Track (anonymously):

- % of users choosing Send vs Bury
- Completion rate after writing
- Drop-off before decision
- Repeat usage rate

Do NOT track:
- content
- emotional classification (unless explicitly consented)

---

## 10. Future Extensions

- Seasonal garden visuals (purely aesthetic)
- Multiple “release rituals” (water, wind, fire metaphor)
- Personalized closing lines (light ML, optional)

---

## 11. Summary

This product is not a messaging tool.

It is:

> A space where words can either be **received**  
> or **released without trace**

The success criteria is not engagement —  
but whether users leave feeling:

> “Something in me is a little quieter now.”

## 12. Send Mode — Detailed Specification

### 12.1 Purpose

Send Mode provides users with the possibility of:

> Being seen by a real person, and potentially receiving a thoughtful response.

It is NOT designed for:
- instant messaging
- guaranteed replies
- problem-solving service

It is designed for:
- being read
- being understood
- occasional meaningful response

---

### 12.2 User Expectations (Critical)

The product MUST clearly communicate:

- Every message will be read
- Not every message will receive a reply
- Replies are delayed and intentional

---

### 12.3 Pre-Send Messaging

Before submission, display:

> “Every message here will be read.  
> Some may receive a reply — not all.”

Optional softer variant:

> “I read every message.  
> Sometimes I reply, when I feel I can respond well.”

---

### 12.4 Submission Flow

#### Step 1 — User selects “Send”

#### Step 2 — Submit message

#### Step 3 — Immediate feedback (IMPORTANT)

User must NOT feel ignored after sending.

Display message:

> “Your message has been received.  
> I’ll take time to read it.”

Optional variants:

- “I’ll read this carefully.”
- “This is now with me.”

---

### 12.5 Identity & Retrieval

#### Anonymous Code System

After submission:

- Generate a **unique message code**
- Display:

> “If there’s a reply, you can return with this code.”

#### Design Principles:

- No account required
- No persistent identity
- Code = lightweight connection

---

### 12.6 Retrieval Flow

User enters code → sees:

- Original message (optional: full or partial)
- Status:
  - “Not yet replied”
  - “Reply available”

---

### 12.7 Reply Design

#### Tone Requirements

Replies must:

- Reference specific parts of the message
- Avoid generic advice
- Allow uncertainty
- Maintain emotional boundaries

#### Example Patterns:

- “You mentioned ___ — I paused there.”
- “I’m not sure if I’m understanding this right, but…”
- “It sounds like this isn’t just about X, but also Y.”

---

### 12.8 Response Levels (Internal System)

To avoid burnout, responses are tiered:

#### 🟢 Level 1 — No Reply
- Message is read but not responded to

#### 🟡 Level 2 — Light Response
- 1–3 sentences
- Acknowledges a key point

#### 🔴 Level 3 — Full Response
- Thoughtful, structured reply

---

### 12.9 Prioritization Logic

Messages may be prioritized based on:

- emotional clarity
- specificity
- resonance with responder

NOT based on:
- urgency signals alone
- frequency of user

---

### 12.10 Safety Boundaries

#### For high-risk content (e.g. self-harm):

System must:

- Avoid attempting therapy
- Provide redirection resources

Example message:

> “I may not be the right person to support this safely.  
> You deserve real-time help.”

(Include local support resources if possible)

---

### 12.11 Time Expectation

System should set expectation:

- Replies may take 1–3 days (or longer)
- No real-time interaction

Optional message:

> “Replies aren’t immediate — they take time.”

---

### 12.12 UX Philosophy

Send Mode is:

- Not efficient
- Not scalable-first
- Not optimized for speed

It is:

> A slow, intentional, human interaction space

---

### 12.13 Key Emotional Outcome

Users should feel:

- “Someone read this”
- “I wasn’t ignored”
- “If I’m replied to, it means something”

NOT:

- “Why didn’t I get a reply?”
- “I was rejected”

---

## 13. Integration with Bury Mode

| Aspect | Send | Bury |
|------|------|------|
| Read by human | Yes | No |
| Reply possible | Yes | No |
| Retrieval | Yes (code) | No (default) |
| Emotional goal | Connection | Release |

---

## 14. System Balance Principle

The system must maintain:

> Scarcity of response = value of response

If replies become:
- too frequent → lose meaning
- too rare → lose trust

Target:
- Users believe replies are real, selective, and intentional