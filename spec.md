# 🌿 Product Spec — "Secret Garden" Messaging Experience

## 1. Overview

**Secret Garden** is an emotional expression product that allows users to write messages and choose between two distinct paths:

1. **Send to Someone (Connection)**
2. **Bury in the Garden (Release)**

The product is designed not just as a messaging tool, but as an **emotional processing space**.

---

## 2. Product Philosophy

The core design principle:

> Users don't always need a response — they need to feel that their emotions have been acknowledged and released.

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
  _"What would you like to say?"_

---

### 3.2 Writing State

- Free text input (no strict limits, but reasonable max length e.g. 2000 chars)
- Minimal UI to reduce pressure
- Autosave required

---

### 3.3 Pre-Send Decision

After writing, user is presented with two options:

---

#### ✉️ Option A: "Send to Me"

**Description:**
> "This message will be read. If there are thoughts to share, a reply may be sent."

**System Behavior:**
- Message is sent to backend
- Stored securely
- Eligible for response (manual or system-defined)

---

#### 🌱 Option B: "Bury in the Garden"

**Description:**
> "This message will not be read. It will be quietly kept here, like something you've put down."

**Key UX Principles:**
- No expectation of response
- Clear boundary: not read, not revisited
- Framed as an act of release

---

## 4. Bury Flow (Critical Experience)

### 4.1 Submission Behavior

When user clicks "Bury":

#### Step 1 — Transition (Ritual Moment)
- The message visually:
  - fades out OR
  - sinks downward (like into soil)

#### Step 2 — Stillness Pause
- UI pauses for ~1–2 seconds
- No abrupt navigation

#### Step 3 — Closure Message

Display one of the following (or randomized):

- "It's no longer in your hands."
- "This has been gently put down."
- "It will stay here, and won't follow you anymore."
- "It's been released."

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

> ⚠️ **Important:** Bury Mode and Send Mode have completely separate data flows. They share no backend logic. This section must be read as two independent subsystems.

---

### 5.0 Data Flow Overview

| | Bury Mode | Send Mode |
|---|---|---|
| Message stored in DB | ❌ Never | ✅ Yes |
| Human reads content | ❌ Never | ✅ Yes |
| Retrieval possible | ❌ No | ✅ Via code |
| Aggregate metrics | ✅ Count only | ✅ Status only |

---

### 5.1 Bury Mode

#### Default Implementation:

- Message is **NOT stored in database**
- Flow is handled entirely in frontend:
  - input → animation → discard

#### Backend:
- Only store **anonymous aggregate metrics**, e.g.:
  - total buried messages count
  - daily counts

---

### 5.2 Bury Mode — Optional Advanced Implementation (Not Default)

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

### For "Bury":

- ❌ No retrieval code
- ❌ No history
- ❌ No "view past messages"

Optional (low emphasis):
- Small opt-in:  
  _"Save a reference code if you may want to revisit"_  
  (not recommended as default)

---

## 7. UX Principles

### 7.1 Avoid Emptiness

To prevent users from feeling:
> "I just pressed a button and nothing happened"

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
  - "This message will not be read"

---

### 8.2 User regrets burying

Design stance:
- No recovery → reinforces "letting go"
- Product must communicate this implicitly through tone

---

### 8.3 User writes harmful content

#### Bury Mode
- Message is never stored or read → no moderation action possible or needed
- No automated keyword scanning in Bury mode (consistent with the "not read" promise)

#### Send Mode
- See Section 12.10 for full safety protocol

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
- Multiple "release rituals" (water, wind, fire metaphor)
- Personalized closing lines (light ML, optional)

---

## 11. Summary

This product is not a messaging tool.

It is:

> A space where words can either be **received**  
> or **released without trace**

The success criteria is not engagement —  
but whether users leave feeling:

> "Something in me is a little quieter now."

---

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

> "Every message here will be read.  
> Some may receive a reply — not all."

Optional softer variant:

> "I read every message.  
> Sometimes I reply, when I feel I can respond well."

---

### 12.4 Submission Flow

#### Step 1 — User selects "Send"

#### Step 2 — Submit message

#### Step 3 — Immediate feedback (IMPORTANT)

User must NOT feel ignored after sending.

Display message:

> "Your message has been received.  
> I'll take time to read it."

Optional variants:

- "I'll read this carefully."
- "This is now with me."

---

### 12.5 Identity & Retrieval

#### Two-Layer System

Retrieval uses a two-layer approach: localStorage as the primary path, anonymous code as the fallback.

**Layer 1 — localStorage (Primary)**
- After submission, store the message code in the user's browser localStorage
- When user returns to the site on the same browser, automatically surface their message status — no action required
- Zero friction for the majority of users

**Layer 2 — Anonymous Code (Fallback)**
- A unique code is generated for every message at submission time
- Displayed quietly on the confirmation screen — not emphasized, just present
- Used when localStorage is unavailable (cleared cache, different device, different browser)

#### Code Display Design

After submission, show the code in a low-pressure way:

> "Your message has been received. I'll take time to read it."  
> _(small, subdued)_ `Code: XXXX-XXXX — keep this if you're on a new device`

Design requirements:
- Code must not compete visually with the confirmation message
- One-tap copy to clipboard
- No instruction to "save this" — tone is informational, not demanding

#### Design Principles:

- No account required
- No persistent identity
- Most users never need to think about the code

---

### 12.6 Retrieval Flow

**localStorage path (default):**
User returns to site → status shown automatically

**Code path (fallback):**
User enters code manually → sees:

- Original message (optional: full or partial)
- Status:
  - "Not yet replied"
  - "Reply available"

---

### 12.7 Reply Design

#### Tone Requirements

Replies must:

- Reference specific parts of the message
- Avoid generic advice
- Allow uncertainty
- Maintain emotional boundaries

#### Example Patterns:

- "You mentioned ___ — I paused there."
- "I'm not sure if I'm understanding this right, but…"
- "It sounds like this isn't just about X, but also Y."

---

### 12.8 Response Levels (Internal System)

To manage responder capacity, responses are tiered. **The responder assigns a level to each message after reading it.**

#### 🟢 Level 1 — No Reply
- Message is read but not responded to
- Responder marks as `read` in admin view
- No notification sent to user (status remains "not yet replied")

#### 🟡 Level 2 — Light Response
- 1–3 sentences
- Acknowledges a key point
- Appropriate when: message is clear but responder has limited capacity, or a brief acknowledgment is more fitting than a full reply

#### 🔴 Level 3 — Full Response
- Thoughtful, structured reply
- Appropriate when: message has depth, specificity, or resonance that warrants more

#### Responder Workflow

1. Open admin view of unread messages (sorted by received time, oldest first)
2. Read message
3. Assign level (1 / 2 / 3)
5. If Level 2 or 3: write reply, mark as `responded`
6. Set a **daily read limit** (e.g. max 10 messages/day) to prevent emotional overload

> ⚠️ Responder self-care note: This work involves absorbing other people's distress. Reading limit is not optional — it is a design constraint.

---

### 12.9 Prioritization Logic

> ⚠️ **Design principle:** The people least able to articulate their pain are often the ones most in need of a response. Prioritization must not systematically exclude them.

Messages are read in **chronological order by default** (oldest first). No message is skipped based on writing quality or clarity.

Response level (Section 12.8) is assigned after reading — not before. Decisions about what to reply to are made from a position of having already read the message, not from surface-level signals.

**The responder may note emotional resonance as a reason to write a fuller reply — but not as a reason to skip a message entirely.**

NOT prioritized based on:
- writing clarity or eloquence
- urgency signals alone
- frequency of user

---

### 12.10 Safety Boundaries

#### Responder Protocol (upon encountering high-risk content)

1. Do **not** attempt to provide therapy or emotional resolution
2. Do **not** ignore the message entirely — acknowledge it was received
3. Send a brief, grounded response that:
   - Does not attempt to counsel
   - Includes local crisis resources (e.g. Taiwan: 1925 安心專線; international: crisis text lines)
   - Does not promise continued support from this platform

Example response:

> "I read what you wrote, and I want you to know it was received.  
> I'm not the right person to support this safely — you deserve real-time help.  
> [Resource name]: [number / link]"

#### Responder Self-Protection

- If a message causes significant distress to the responder: step away, do not reply that session
- Assign Level 1 (no reply) if unable to respond safely — user welfare and responder welfare are both real constraints
- Consider designating a trusted person to review safety-flagged messages if volume increases

---

### 12.11 Time Expectation

System should set expectation:

- Replies may take 1–3 days (or longer)
- No real-time interaction

Optional message:

> "Replies aren't immediate — they take time."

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

- "Someone read this"
- "I wasn't ignored"
- "If I'm replied to, it means something"

NOT:

- "Why didn't I get a reply?"
- "I was rejected"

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