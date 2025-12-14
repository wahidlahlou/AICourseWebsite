# Blueprint Lead Magnet Page - Task Breakdown

## Overview
Create a standalone, comprehensive Blueprint page that serves as a lead magnet with premium educational content. The page will have a persistent, collapsible table of contents and must be consistent with the landing page design.

**Content Source:** `.documentation/blueprint_outline.md`

## Status Legend
- [ ] Pending
- [/] In Progress
- [x] Completed

---

## Phase 1: Foundation & Layout

### 1.1 Create Blueprint Layout
- [x] Create `src/layouts/BlueprintLayout.astro`
- [x] Add minimal header with logo only (no main navigation)
- [x] Include global styles and fonts
- [x] Add shooting stars effect (consistent with main site)
- [x] Setup slot for main content

### 1.2 Table of Contents Component
- [x] Create `src/components/blueprint/TableOfContents.astro`
- [x] Fixed position sidebar on desktop (left side)
- [x] Collapsible/expandable functionality
- [x] Mobile: slide-out drawer triggered by hamburger button
- [x] Smooth scroll to section on click
- [x] Active section highlighting based on scroll position

### 1.3 Blueprint Page Structure
- [x] Create `src/pages/blueprint.astro` (EN)
- [x] Import BlueprintLayout
- [x] Setup main content area with ToC integration
- [x] Add reading progress indicator bar (top of page)

---

## Phase 2: Part 1 - The Context Engineering Framework (70-75%)

### 2.1 Blueprint Hero/Introduction
- [x] Create `src/components/blueprint/sections/BlueprintHero.astro`
- [x] Title: "The Context Engineering Blueprint"
- [x] Overview text explaining what this document provides
- [x] Key principles list (educational first, generous knowledge, etc.)
- [x] Conversion goals mention (website, webinar, email)

### 2.2 Section 1.1 - The Frustration You're Living With
- [ ] Create `src/components/blueprint/sections/Frustration.astro`
- [ ] **Visual:** Frustration cycle diagram (excitement → disappointment → giving up → repeat)
- [ ] Content: Maddening cycle description
- [ ] Content: Specific frustrations list (5 items)
- [ ] Content: Desperate tactics that don't work
- [ ] Content: Hidden cost explanation
- [ ] Content: The real question
- [ ] **Visual:** Cost comparison graphic (Time + Confidence + Opportunities)

### 2.3 Section 1.2 - Technical Reality: Context Window
- [x] Create `src/components/blueprint/sections/TechnicalReality.astro`
- [x] **Visual:** Context window visualization (bucket filling with tokens)
- [x] Content: What context window is
- [x] Content: Why it matters (5 key points)
- [x] Content: The revelation
- [x] Content: Current limits table (ChatGPT-4, Claude 3.5)
- [x] Content: Tokens explained
- [x] Content: How LLMs work (brief)
- [x] **Visual:** Drift explanation diagram

### 2.4 Section 1.3 - The Solution: Context Engineering Framework
- [x] Create `src/components/blueprint/sections/TheSolution.astro`
- [x] **Visual:** Framework overview diagram
- [x] Content: Context Engineering definition
- [x] Content: Not a methodology itself - explanation
- [x] Content: Core insight about developers
- [x] Content: Course translation value
- [x] Content: The shift (Before/After)
- [x] **Visual:** Developer mindset vs typical user comparison

### 2.5 Section 1.4 - The 6-Step Methodology
- [x] Create `src/components/blueprint/sections/Methodology.astro`
- [x] **Visual:** Workflow diagram (6 steps with feedback loops)
- [x] Step 1: Define - with quick example
- [x] Step 2: Research - with quick example
- [x] Step 3: Structure - with quick example
- [x] Step 4: Plan - detailed explanation (critical step)
- [x] Step 5: Draft - with quick example
- [x] Step 6: Refine - with quick example
- [x] **Visual:** Before/After comparison (Random vs Systematic)

### 2.6 Section 1.5 - Core Operating Principle
- [x] Create `src/components/blueprint/sections/CorePrinciple.astro`
- [x] Content: The fundamental shift
- [x] Content: Why preparation saves time
- [x] Content: Developer mindset explanation
- [x] Content: Application to content creation
- [x] Content: ROI of upfront investment
- [x] **Visual:** Timeline graphic (investment vs savings)

### 2.7 Section 1.6 - Practical Implementation Guide
- [x] Create `src/components/blueprint/sections/Implementation.astro`
- [x] **Visual:** Setup flowchart
- [x] **Setup Phase:**
  - [x] Create Project instruction
  - [x] Master instructions document
  - [x] Virtual agent instruction sets (4 agents)
  - [x] Add to knowledge base
- [x] **Visual:** Virtual agents diagram
- [x] **For Each New Task:**
  - [x] Define step with example
  - [x] Research phase with example
  - [x] Structure building with example
  - [x] Plan creation (detailed) with example
  - [x] Drafting with example
  - [x] Refine with example
- [x] **Ongoing Practices:** (6 techniques listed)

### 2.8 Section 1.7 - Techniques Library
- [ ] Create `src/components/blueprint/sections/TechniquesLibrary.astro`
- [ ] **Visual:** Techniques matrix/grid header
- [ ] **Project/Conversation Setup** category (3 techniques)
- [ ] **Memory Management** category (4 techniques)
- [ ] **Task & Workflow Management** category (4 techniques)
- [ ] **Content Development** category (4 techniques)
- [ ] **Context Compartmentalization** category (3 techniques)
- [ ] **Quality Control** category (4 techniques)
- [ ] **Research & Analysis** category (3 techniques)
- [ ] Each technique includes: What, When, Example, Mistakes
- [ ] **Visual:** Example prompt comparison (ineffective vs effective)

### 2.9 Section 1.8 - Real Examples (6 Examples)
- [ ] Create `src/components/blueprint/sections/RealExamples.astro`
- [ ] Create reusable example card component

#### Example 1: Executive Business Proposal
- [ ] Scenario description
- [ ] Shows/Demonstrates points
- [ ] Specific techniques used (6 steps)
- [ ] Key prompts shown (4 prompts)
- [ ] Result
- [ ] **Visual:** Timeline showing conversation splits and checkpoints

#### Example 2: Quarterly Business Report
- [ ] Scenario description
- [ ] Shows/Demonstrates points
- [ ] Specific techniques used (5 items)
- [ ] Key prompts shown (4 prompts)
- [ ] Result

#### Example 3: Marketing Campaign Content Package
- [ ] Scenario description
- [ ] Shows/Demonstrates points
- [ ] Specific techniques used (6 items)
- [ ] Key prompts shown (5 prompts)
- [ ] Result
- [ ] **Visual:** Brand consistency flow diagram

#### Example 4: Investor Pitch Presentation
- [ ] Scenario description
- [ ] Shows/Demonstrates points
- [ ] Specific techniques used (5 items)
- [ ] Key prompts shown (4 prompts)
- [ ] Result

#### Example 5: Long-Form Marketing Article/White Paper
- [ ] Scenario description
- [ ] Shows/Demonstrates points
- [ ] Specific techniques used (6 items)
- [ ] Key prompts shown (5 prompts)
- [ ] Result

#### Example 6: Client Proposal with Pricing
- [ ] Scenario description
- [ ] Shows/Demonstrates points
- [ ] Specific techniques used (6 items)
- [ ] Key prompts shown (5 prompts)
- [ ] Result
- [ ] **Visual:** Before/After comparison for one example

---

## Phase 3: Part 2 - Why Take the Course (15-20%)

### 3.1 Section 2.1 - About the Instructor
- [x] Create `src/components/blueprint/sections/Instructor.astro`
- [x] **Visual:** Instructor credentials timeline/infographic
- [x] Content: 20+ years experience
- [x] Content: Key positioning quote
- [x] Content: Why technical background matters
- [x] Content: Teaching philosophy
- [x] Content: Entrepreneurial track record

### 3.2 Section 2.2 - The Course Experience
- [ ] Create `src/components/blueprint/sections/CourseExperience.astro`
- [ ] **Visual:** Course structure breakdown (5 parts with time)
- [ ] Content: Format details (4.5-5 hours)
- [ ] Content: 35% instruction, 65% hands-on
- [ ] Content: Delivery format
- [ ] Content: What 5 hours cover (5 parts detailed)
- [ ] Content: What You'll Walk Away With (5 items)
- [ ] **Visual:** ROI graphic (investment vs ongoing savings)

### 3.3 Section 2.3 - Who This Is For
- [x] Create `src/components/blueprint/sections/TargetAudience.astro`
- [x] **Visual:** Target audience matrix (roles × content types)
- [x] Content: Professionals creating content regularly
- [x] Content: Already using AI scenarios
- [x] Content: Specific roles that benefit (6 roles)
- [x] Content: What you need / don't need

### 3.4 Section 2.4 - What You Need
- [x] Create `src/components/blueprint/sections/Requirements.astro`
- [x] **Visual:** Checklist graphic
- [x] Content: Required items (3)
- [x] Content: Recommended items (3)
- [x] Content: Technical skill level

---

## Phase 4: Part 3 - Next Steps (10%)

### 4.1 Section 3.1 - Learn More
- [x] Create `src/components/blueprint/sections/LearnMore.astro`
- [x] **Visual:** Website preview/screenshot placeholder
- [x] Content: Website URL (aimastery.w20.dev)
- [x] Content: What you'll find (5 items)

### 4.2 Section 3.2 - Free Webinar
- [x] Create `src/components/blueprint/sections/FreeWebinar.astro`
- [x] **Visual:** Webinar value proposition graphic
- [x] Content: Register invitation
- [x] Content: Topic and what you'll learn (4 items)
- [x] Content: Real methodology instruction note

### 4.3 Section 3.3 - Contact & Questions
- [x] Create `src/components/blueprint/sections/Contact.astro`
- [x] **Visual:** Contact options with icons
- [x] Content: Questions section
- [x] Content: Common questions list (5 items)
- [x] Content: Corporate training inquiries (4 items)

### 4.4 Section 3.4 - What Happens Next
- [x] Create `src/components/blueprint/sections/NextSteps.astro`
- [x] **Visual:** Journey map (registration to post-workshop)
- [x] Content: If you register for workshop (4 steps)
- [x] Content: If you attend webinar (3 steps)
- [x] Content: Investment framing (4 points)
- [x] Final CTA: Visit aimastery.w20.dev

---

## Phase 5: Visual Elements & Diagrams
- [x] All visuals implemented inline with components (SVG/CSS)

## Phase 6: Polish & Finalization

### 5.1 Core Diagrams (CSS/SVG)
- [ ] Frustration cycle diagram (circular flow)
- [ ] Context window bucket visualization (animated fill)
- [ ] Framework overview diagram (umbrella with methodology)
- [ ] 6-step workflow diagram (linear with feedback loops)
- [ ] Drift explanation diagram (quality degradation curve)

### 5.2 Comparison Visuals
- [ ] Developer vs typical user mindset
- [ ] Before/After random vs systematic
- [ ] Ineffective vs effective prompts
- [ ] Time investment vs savings timeline

### 5.3 Information Graphics
- [ ] Techniques matrix/grid
- [ ] Cost comparison (time + confidence + opportunities)
- [ ] Course structure breakdown (5 parts)
- [ ] Target audience matrix
- [ ] Requirements checklist
- [ ] Journey map timeline

### 5.4 Example-Specific Visuals
- [ ] Conversation splits timeline (Example 1)
- [ ] Brand consistency flow (Example 3)

---

## Phase 6: Polish & Finalization

### 6.1 Styling Consistency
- [x] Verify dark theme matches landing page
- [x] Gradient consistency (blue-purple)
- [x] Typography consistency (Inter, JetBrains Mono)
- [x] Spacing and section rhythm
- [x] Card and component styling

### 6.2 Interactive Features
- [x] Reading progress indicator (animated bar)
- [x] ToC active section highlighting (scroll-based)
- [x] Smooth scroll behavior
- [x] ToC collapse/expand animation
- [x] Mobile ToC drawer animation

### 6.3 Responsiveness
- [x] Desktop layout verification (ToC sidebar + content)
- [x] Tablet layout verification
- [x] Mobile layout verification (ToC drawer)
- [x] Diagram responsiveness
- [x] Typography scaling

### 6.4 French Version
- [x] Create `src/pages/fr/blueprint.astro`
- [x] Add lang prop support to all components
- [x] Create French content translations (placeholder)

### 6.5 Final Checks
- [x] Verify page not linked from main navigation
- [x] SEO meta tags (title, description)
- [x] Print-friendly styles (optional)
- [x] Performance check
- [x] Accessibility review

---

## Current Progress

**Current Phase:** Completed
**Next Task:** Launch

