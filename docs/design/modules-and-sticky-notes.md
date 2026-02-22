# NoteChat Module System & Sticky Notes: Design Thinking

**Status:** Pre-design exploration
**Date:** February 2026
**Authors:** NoteChat team

---

## Table of Contents

1. [The Big Picture: Why Modules](#the-big-picture)
2. [Psychology of Sticky Notes](#psychology-of-sticky-notes)
3. [Sticky Notes in the Context of NoteChat](#sticky-notes-in-notechat)
4. [Where It Lives: Layout Architecture](#where-it-lives)
5. [The Module System: Architecture Thinking](#module-system-architecture)
6. [Sticky Notes Module: Deep Design](#sticky-notes-deep-design)
7. [AI Integration Philosophy](#ai-integration-philosophy)
8. [Interaction Patterns](#interaction-patterns)
9. [Visual Language](#visual-language)
10. [Open Questions & Trade-offs](#open-questions)

---

## 1. The Big Picture: Why Modules <a name="the-big-picture"></a>

NoteChat today is a single-purpose tool: converse with your Apple Notes. That's powerful, but it's also a single verb. The module system introduces a second dimension: **ambient tools that live alongside the conversation**.

The key insight is that conversation is linear but thinking is spatial. When someone is chatting with their notes, they're also:
- Having side-thoughts they don't want to lose
- Wanting to pin something they just learned
- Needing a scratch space that's faster than typing a full question
- Building mental models that don't fit in a chat thread

Modules fill this gap. They're **cognitive prosthetics** that sit beside the conversation - not replacing it, not competing with it, but complementing it.

### What modules are NOT:
- They are not tabs (we don't want to hide the chat)
- They are not plugins in the traditional sense (no marketplace complexity)
- They are not settings or configuration
- They are not a second app bolted onto the first

### What modules ARE:
- Living, breathing tools that coexist with the chat
- Surfaces for different modes of thought
- Extensions of the NoteChat mind, not the NoteChat interface
- Things that talk to the AI and to each other

---

## 2. Psychology of Sticky Notes <a name="psychology-of-sticky-notes"></a>

Before designing anything, we need to understand *why* sticky notes exist in the physical world and what human need they serve.

### 2.1 The Cognitive Science

Sticky notes serve several deep psychological functions:

**Externalized Memory (Cognitive Offloading)**
When you write something on a sticky note, you're telling your brain: "You don't need to hold this anymore." This isn't laziness - it's intelligent resource allocation. Working memory is limited to roughly 4 items. Every thought you externalize frees cognitive capacity for deeper thinking. The sticky note is a memory prosthetic.

**Permanence Through Impermanence**
This is the paradox that makes sticky notes brilliant. They feel temporary - you *could* throw them away. That lowers the psychological barrier to writing anything down. You don't need to decide if it's "worth" recording. But they also stick around until you deliberately remove them. This dual nature (low-commitment capture, persistent presence) is rare in digital tools and hard to replicate.

**Spatial Cognition**
Humans are spatial thinkers. The physical arrangement of sticky notes on a desk or monitor creates a geography of thought. The note near the top-right of your monitor means something different than the one stuck to your coffee mug. Location carries meaning without any formal system. Digital sticky notes that are confined to a scrollable list lose this entirely.

**Visibility = Accountability**
Unlike a notebook page or a to-do app buried behind an icon, sticky notes are always visible. They exist in your peripheral vision. This passive visibility creates gentle, persistent accountability. You don't have to "check" your sticky notes - they check on you.

**Constraint Breeds Clarity**
The physical size of a sticky note forces brevity. You can't write a paragraph. This constraint is a feature: it forces you to distill a thought to its essence. "Call dentist." "Blog post about X." "Ask Sarah about the API." The format imposes clarity.

**Color as Emotion and Category**
People intuitively use color on sticky notes, and interestingly, different people use color differently. Some use it for priority (red = urgent). Some use it for category (yellow = work, blue = personal). Some use it purely aesthetically. The flexibility of color meaning - where the user defines the system, not the tool - is key.

### 2.2 What People Actually Do With Sticky Notes

Observing real behavior reveals patterns:

1. **Quick capture** - "I'll forget this if I don't write it down right now"
2. **Visual reminders** - "I need to see this every time I look at my screen"
3. **Thinking out loud** - Half-formed thoughts that aren't ready for a proper note
4. **Bridging contexts** - Moving information between apps, conversations, meetings
5. **Emotional processing** - Affirmations, motivational quotes, things that ground you
6. **Spatial organization** - Grouping related thoughts, creating visual hierarchies

### 2.3 Where Digital Sticky Notes Fail

Most digital sticky note implementations lose the magic because they:
- Over-formalize (adding titles, tags, dates, categories)
- Under-visualize (reducing notes to a list instead of a space)
- Ignore spatial memory (notes are sorted, not placed)
- Add too much friction (multiple clicks to create)
- Don't integrate (they're an island, disconnected from workflow)
- Treat all notes the same (no size, color, emphasis variance)

---

## 3. Sticky Notes in the Context of NoteChat <a name="sticky-notes-in-notechat"></a>

Here's where it gets interesting. NoteChat isn't a generic productivity app. It's an AI-powered interface to your Apple Notes. Sticky notes in NoteChat need to be *of* this world, not imported from a different one.

### 3.1 The Relationship Between Stickies and Apple Notes

Think of it as a lifecycle:

```
Fleeting Thought  -->  Sticky Note  -->  Apple Note  -->  Searchable Knowledge
  (in your head)     (quick capture)    (developed)     (via NoteChat AI)
```

Sticky notes are the **upstream** of Apple Notes. They're where thoughts begin before they're ready to become "real" notes. This is a natural fit because NoteChat already deals with the downstream (searching and chatting with existing notes). Sticky notes complete the cycle.

### 3.2 The AI Angle

This is where NoteChat's sticky notes become something no other sticky note tool can be:

**The AI sees your stickies.** Not in a creepy way - in a useful way. Imagine:

- You write a sticky: "Look into vector databases for the project"
- Later, you ask NoteChat: "What was I thinking about for the project?"
- The AI can reference both your Apple Notes *and* your stickies
- The sticky becomes part of your searchable knowledge, even before it becomes a proper note

**The AI can act on stickies.** A sticky note isn't just passive text:

- "Summarize my meeting notes from last week" as a sticky could trigger the AI to prepare that summary and hold it ready
- A sticky could become a standing query - something the AI checks against periodically
- Multiple related stickies could be analyzed: "You have 4 stickies about Project X - want me to draft a note consolidating them?"

**The AI can suggest stickies.** After a conversation, the AI might notice:

- "You mentioned wanting to follow up on three things. Want me to create stickies for those?"
- Pattern recognition across conversations: "You keep asking about deployment - want a sticky reminder to document the process?"

### 3.3 Why This Matters for NoteChat Specifically

NoteChat's identity is: **your notes, supercharged by AI**. Sticky notes extend this to: **your thoughts, captured and supercharged by AI**. It's the same philosophy, applied earlier in the thinking lifecycle.

---

## 4. Where It Lives: Layout Architecture <a name="where-it-lives"></a>

This is the critical design decision. Let's think through the options.

### Current Layout

```
+--------------------------------------------------+
|  HEADER (Logo + Actions)                         |
+--------------------------------------------------+
|                                                  |
|              CHAT (single column)                |
|              centered, max-w-2xl                 |
|                                                  |
+--------------------------------------------------+
|  INPUT BAR (Folder selector + Input + Send)      |
+--------------------------------------------------+
```

### Option A: Module Zone Between Header and Chat

```
+--------------------------------------------------+
|  HEADER                                          |
+--------------------------------------------------+
|  MODULE ZONE (collapsible, horizontal)           |
|  [ Sticky Notes ] [ Future Module ] [ ... ]      |
+--------------------------------------------------+
|                                                  |
|              CHAT                                |
|                                                  |
+--------------------------------------------------+
|  INPUT BAR                                       |
+--------------------------------------------------+
```

**Pros:** Visible, doesn't compete with chat width, natural reading order (top-down). Modules can expand/collapse vertically.
**Cons:** Pushes chat content down, vertical real estate is precious. On smaller screens this could feel cramped. Expanded stickies would eat significant vertical space.

### Option B: Right Panel (Third Column)

```
+--------------------------------------------------+
|  HEADER                                          |
+------------------------------+-------------------+
|                              |                   |
|        CHAT                  |   MODULE PANEL    |
|        (main content)        |   (Stickies, etc) |
|                              |                   |
+------------------------------+-------------------+
|  INPUT BAR                   |                   |
+------------------------------+-------------------+
```

**Pros:** Stickies are always visible alongside chat (spatial coexistence). Doesn't reduce chat vertical space. Natural for spatial thinkers. Feels like a workspace, not just a chat app.
**Cons:** Reduces chat width. Needs graceful responsive behavior. Could feel cluttered.

### Option C: Floating/Overlay Modules

```
+--------------------------------------------------+
|  HEADER                                          |
+--------------------------------------------------+
|                        +------------------+      |
|        CHAT            | Sticky Note 1   |      |
|                        +------------------+      |
|                   +------------------+           |
|                   | Sticky Note 2   |            |
|                   +------------------+           |
+--------------------------------------------------+
|  INPUT BAR                                       |
+--------------------------------------------------+
```

**Pros:** Most faithful to physical sticky notes. Spatial placement is real. Feels "magical" and delightful. Users can arrange freely.
**Cons:** Can overlap chat content. Hard to manage on small screens. Accessibility challenges. Z-index complexity.

### Option D: Hybrid - Module Bar + Expandable Panel

```
+--------------------------------------------------+
|  HEADER                                          |
+--------------------------------------------------+
|  MODULE BAR: [Stickies v] [Module 2] [+]        |
+------------------------------+-------------------+
|                              |                   |
|        CHAT                  |   STICKIES PANEL  |
|                              |   (when expanded) |
|                              |                   |
+------------------------------+-------------------+
|  INPUT BAR                                       |
+--------------------------------------------------+
```

**Pros:** Module bar is minimal (just icons/labels). Expanding a module opens a right panel. Chat keeps its space when no module is active. Clear visual hierarchy. Scalable to many modules.
**Cons:** Two-step interaction (click module, then use panel). Slightly more complex architecture.

### Recommendation: Option D (Hybrid)

This is the most forward-thinking because:
1. The module bar is a permanent, lightweight affordance that says "there's more here"
2. The panel appears only when needed, preserving the clean chat experience
3. It scales: future modules (timers, bookmarks, canvas, etc.) get the same treatment
4. The collapsed state is just a thin bar - minimal visual cost
5. It matches Apple's approach to panels (Finder inspector, Xcode utilities, etc.)

The module bar itself could live either between header and chat OR as a slim sidebar on the left edge. Between header and chat feels more natural for NoteChat since the app currently has no left sidebar.

---

## 5. The Module System: Architecture Thinking <a name="module-system-architecture"></a>

### 5.1 Module Interface

Every module, including sticky notes, should implement a consistent interface:

```
Module {
  id: string               // "sticky-notes", "timers", etc.
  name: string             // "Sticky Notes"
  icon: Component          // SVG icon for the module bar
  barPreview: Component    // What shows in the module bar (collapsed state)
  panel: Component         // Full panel content (expanded state)
  badge?: number | string  // Optional badge (e.g., "3" for 3 active stickies)

  // Lifecycle
  onActivate()             // When user opens the module
  onDeactivate()           // When user closes it
  onChatMessage(message)   // Module can react to chat messages

  // AI Integration
  getContext(): string     // What the AI knows about this module's state
  onAISuggestion(data)     // AI can push suggestions to the module
}
```

### 5.2 Module Communication

Modules should be able to:
- **Read from chat context** (know what the user is talking about)
- **Write to chat context** (add their state to AI prompts)
- **Trigger actions** (e.g., "promote this sticky to an Apple Note")
- **Receive AI suggestions** (e.g., AI creates a sticky from conversation)

### 5.3 User Customization

Users should be able to:
- Reorder modules in the bar (drag and drop)
- Hide/show modules
- Choose which modules auto-expand
- Set module-specific preferences (e.g., default sticky color)

This doesn't need to be complex at launch - even just show/hide and reorder is enough.

---

## 6. Sticky Notes Module: Deep Design <a name="sticky-notes-deep-design"></a>

### 6.1 Core Interactions

**Create a Sticky**
- One click/tap on a "+" in the module bar or panel
- Immediately editable (no dialog, no form, no title field)
- Auto-focus on the text area
- Default color, changeable after creation
- Keyboard shortcut: `Cmd+Shift+N` (mirrors Apple's new note shortcut pattern)

**Edit a Sticky**
- Click to edit, click away to save
- No explicit save button (auto-save on blur)
- Text only at v1 (no images, no rich formatting)
- Character limit around 280 characters (tweet-length constraint = clarity)

**Collapse/Expand the Stickies Panel**
- Click the module icon in the bar to toggle
- Smooth spring animation (consistent with existing Framer Motion patterns)
- Collapsed state shows a badge count of active stickies
- Panel remembers its state between sessions

**Organize Stickies**
- Drag to reorder within the panel
- Color picker (5-6 colors, Apple-inspired pastels)
- No folders, no tags, no categories at v1 (constraint is a feature)
- Stickies are ordered by user arrangement, not by date

**Delete/Archive a Sticky**
- Swipe left or click a subtle "x" on hover
- Deleted stickies go to a "recently deleted" that auto-clears after 7 days
- This matches Apple's Notes behavior and reduces deletion anxiety

**Promote to Apple Note**
- A single action that takes a sticky's content and creates a new Apple Note
- The sticky gets a subtle visual indicator that it's been "promoted"
- Optionally, the sticky remains (as a reference) or is archived

### 6.2 Panel Layout

```
+---------------------------+
|  STICKIES          [+] [-]|  <- Title, Add button, Collapse
+---------------------------+
|                           |
|  +-----+  +-----+        |
|  |     |  |     |        |  <- Grid of sticky cards
|  | ... |  | ... |        |     (2 columns in panel)
|  +-----+  +-----+        |
|                           |
|  +-----+  +-----+        |
|  |     |  |     |        |
|  | ... |  | ... |        |
|  +-----+  +-----+        |
|                           |
+---------------------------+
|  AI: "3 stickies about    |  <- AI insight bar (subtle)
|  Project X - consolidate?"|
+---------------------------+
```

### 6.3 Individual Sticky Card

```
+---------------------------+
|  ________________________ |  <- Text area (auto-sizing)
|  |Quick capture text    | |
|  |fits here naturally   | |
|  |_____________________| |
|                           |
|  [color] [promote]  3h   |  <- Actions + relative time
+---------------------------+
```

- Card has a subtle paper-like shadow
- Background color fills the entire card
- Rounded corners (matching app's rounded-lg, 8px)
- Hover reveals action icons (color picker, promote to note)
- Relative timestamp ("3h", "2d", "just now")
- No title field - the content IS the identity

### 6.4 The Collapsed State (Module Bar)

When the panel is collapsed, the module bar shows:

```
[ Sticky Notes (3) ]
```

Or with a richer preview:

```
[ [yellow square] [blue square] [pink square] +2 more ]
```

The colored squares are tiny indicators of your stickies' colors - a glanceable visual that conveys "you have stuff here" without needing to open the panel. This is the kind of detail that makes things feel magical.

---

## 7. AI Integration Philosophy <a name="ai-integration-philosophy"></a>

### 7.1 Principles

1. **AI is aware, not intrusive.** The AI knows your stickies exist and can reference them, but doesn't nag you about them.
2. **AI suggests, user decides.** The AI might suggest creating a sticky, consolidating stickies, or promoting one to a note - but never does it without consent.
3. **Stickies enhance AI context.** When you ask the AI a question, your stickies are part of the context (weighted lower than Apple Notes, but present). This means the AI has a more complete picture of your thinking.
4. **AI can surface patterns.** "You've written 5 stickies this week about travel planning. Want me to find your travel-related notes?"

### 7.2 Technical Integration

The AI prompt context gets extended:

```
Current sticky notes:
- "Look into vector databases" (yellow, 3 hours ago)
- "Call dentist Tuesday" (pink, 1 day ago)
- "Blog post idea: why local-first matters" (blue, 2 days ago)
```

This is appended to the existing prompt context alongside Apple Notes content. The AI instruction gets a new section:

```
You also have access to the user's sticky notes - these are quick
captures and thoughts. They may be relevant to the conversation.
Reference them when helpful, but don't force connections.
```

### 7.3 Proactive AI Features (Future)

- **Post-conversation stickies:** After a chat, AI suggests: "Want to save these 2 action items as stickies?"
- **Sticky completion:** When a sticky says "Call dentist" and the user later mentions they called the dentist in a note, the AI could suggest archiving the sticky.
- **Sticky expansion:** "This sticky about 'API redesign ideas' - want me to search your notes for related content and draft a more detailed note?"
- **Morning briefing:** When the app opens, the AI could offer: "You have 4 active stickies. 'Call dentist' is 3 days old - still relevant?"

---

## 8. Interaction Patterns <a name="interaction-patterns"></a>

### 8.1 Creating a Sticky from Chat

User is in a conversation and wants to capture something:

1. **Option A:** User selects text in a chat response, right-click menu shows "Save as Sticky"
2. **Option B:** User types in chat: "Save as sticky: call dentist Tuesday" and the AI creates it
3. **Option C:** Keyboard shortcut `Cmd+Shift+N` opens a quick-capture overlay anywhere in the app

All three should work. Option C is the fastest and feels the most magical - a floating input appears center-screen, you type, press Enter, it flies to the stickies panel with a satisfying animation.

### 8.2 Quick Capture Overlay

```
+--------------------------------------------------+
|                                                  |
|         +----------------------------+           |
|         |  What's on your mind?      |           |
|         |  [________________________]|           |
|         |  [yellow] [blue] [pink]    |           |
|         +----------------------------+           |
|                                                  |
+--------------------------------------------------+
```

- Appears with a subtle backdrop blur (like Apple's spotlight)
- Auto-dismisses on Escape or clicking outside
- After entering text + Enter: the note visually "flies" to the stickies area
- This animation - the note shrinking and traveling to its destination - is the "magic"

### 8.3 The Promote Flow

When a sticky note is ready to become an Apple Note:

1. User clicks the "promote" icon on a sticky
2. A smooth expansion animation transforms the sticky card into a larger editing surface
3. The content is pre-filled, user can add more detail
4. "Create Note" button sends it to Apple Notes via the existing Electron bridge
5. The sticky gets a subtle checkmark overlay (promoted, but still visible)
6. Animation: the sticky card "sends" a copy upward (toward the Apple Notes connection indicator)

### 8.4 AI Suggestion Flow

When the AI has something to say about stickies:

1. A subtle highlight appears at the bottom of the stickies panel
2. The suggestion is phrased as a question, never an assertion
3. User can dismiss, accept, or modify
4. Accepted suggestions animate into action (new sticky appears, stickies merge, etc.)

---

## 9. Visual Language <a name="visual-language"></a>

### 9.1 Staying True to NoteChat

The sticky notes must feel native to NoteChat's existing design:

- **Background:** Sticky cards sit on the same `#F7F3EB` beige canvas
- **Typography:** System font stack (`font-apple`), same weights and sizes
- **Shadows:** `shadow-sm` for cards, consistent with chat bubbles
- **Borders:** `border-gray-100` or `border-gray-200`, same 1px weight
- **Border radius:** `rounded-lg` (8px), matching chat bubbles
- **Animations:** Framer Motion springs with `stiffness: 300, damping: 25`

### 9.2 Sticky Note Colors (Apple-Inspired Pastels)

These should feel warm and organic, not corporate:

| Name    | Hex       | Usage Suggestion          |
|---------|-----------|---------------------------|
| Lemon   | `#FFF9C4` | Default / general         |
| Peach   | `#FFE0B2` | Warm / personal           |
| Rose    | `#F8BBD0` | Urgent / emotional        |
| Sky     | `#B3E5FC` | Work / professional       |
| Mint    | `#C8E6C9` | Ideas / creative          |
| Lavender| `#E1BEE7` | Questions / follow-ups    |

Note: The "usage suggestions" are just hints in a tooltip. Users define their own meaning. The system never enforces categories.

### 9.3 The "Paper" Feel

Sticky note cards should feel slightly different from chat bubbles to create visual distinction:

- A very subtle paper texture or grain (CSS noise filter, extremely faint)
- Slightly larger shadow than chat bubbles (they "sit on top" of the interface)
- A tiny fold/curl in one corner (CSS triangle, 6px, purely decorative)
- When hovered, they "lift" slightly (translateY -1px, shadow increase)

This creates the impression that stickies are a different material than the rest of the UI - they're paper sitting on a desk, while chat bubbles are part of the screen.

### 9.4 Animations That Feel "Magical"

- **Creation:** New sticky appears with a spring scale animation (0 -> 1.05 -> 1) with a subtle rotation (-2deg -> 0)
- **Deletion:** Sticky crumples slightly (scaleY: 0.8) then fades and slides away
- **Reorder:** Other stickies smoothly reflow with layout animation
- **Promote:** Sticky briefly glows, then a "ghost copy" flies upward and fades
- **Quick capture:** Input text morphs into a sticky card shape and flies to the panel
- **Panel open/close:** Panel slides in from the right with spring physics, stickies inside stagger in (50ms delay each)

---

## 10. Open Questions & Trade-offs <a name="open-questions"></a>

### Questions We Need to Resolve

**Q1: Panel or floating?**
Should expanded stickies live in a fixed panel (right column) or float freely over the chat? Panel is cleaner and more predictable. Floating is more magical and spatial. Recommendation: Start with panel, explore floating later as an advanced view.

**Q2: How many stickies before it's too many?**
Physical sticky notes have a natural limit (you run out of monitor space). Digital doesn't. Should we cap at, say, 20? Or offer "pages" of stickies? Or let the AI help manage? Recommendation: No hard cap, but after 12+ stickies, the AI gently suggests: "You have a lot of active stickies. Want to review which ones are still relevant?"

**Q3: Persistence model?**
Where do stickies live? Options:
- Local storage (Electron store) - simple, fast, no sync
- SQLite alongside the notes database - queryable, backup-friendly
- Apple Notes integration (as a special folder) - syncs across devices
Recommendation: SQLite at first (consistent with existing data patterns), with Apple Notes sync as a future premium feature.

**Q4: Search and stickies?**
When the AI searches for context to answer a question, should stickies be included in the similarity search results? Recommendation: Yes, but with lower weight. Stickies are signal, not noise. They represent the user's active thinking.

**Q5: Module bar placement?**
Between header and chat? Left sidebar? Right edge? Recommendation: Slim horizontal bar below the header. It's a natural extension of the header's action area. As the module system grows, it could evolve into a left sidebar.

**Q6: Mobile / small screen behavior?**
On smaller windows, the right panel would be problematic. Options: full-screen overlay, bottom sheet, or hidden behind a button. Recommendation: Bottom sheet that slides up (matches iOS conventions, consistent with NoteChat's Apple-first philosophy).

### Deliberate Constraints for v1

1. **Text only** - no images, checklists, or rich formatting on stickies
2. **No folders or tags** - the spatial arrangement IS the organization
3. **No sharing** - stickies are personal, private, fast
4. **No sync** - local only at launch
5. **Max 280 characters** - the constraint breeds clarity
6. **5-6 colors only** - enough for meaning, not enough for overwhelm
7. **One module at a time** - only one panel open (avoid dashboard creep)

These constraints can be relaxed in future versions based on user feedback. It's easier to add than to remove.

---

## Summary: The North Star

Sticky notes in NoteChat should feel like **thinking out loud in a room where your AI assistant can hear you**. They're not notes - Apple Notes are for notes. They're not tasks - a task manager is for tasks. They're the space between thought and action, between having an idea and doing something with it.

The magic happens because:
1. They're **zero-friction** (one shortcut to capture)
2. They're **always visible** (spatial presence, not buried in a menu)
3. They're **AI-connected** (the AI understands your stickies as part of your mental context)
4. They're **promotable** (a sticky can grow into a full note when it's ready)
5. They're **beautiful** (paper-like, warm colors, spring animations)

This isn't just a feature. It's the beginning of NoteChat becoming a thinking environment, not just a chat interface.
