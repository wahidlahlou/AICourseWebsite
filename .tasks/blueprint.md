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
- [ ] Create `src/layouts/BlueprintLayout.astro`
- [ ] Add minimal header with logo only (no main navigation)
- [ ] Include global styles and fonts
- [ ] Add shooting stars effect (consistent with main site)
- [ ] Setup slot for main content

### 1.2 Table of Contents Component
- [ ] Create `src/components/blueprint/TableOfContents.astro`
- [ ] Fixed position sidebar on desktop (left side)
- [ ] Collapsible/expandable functionality
- [ ] Mobile: slide-out drawer triggered by hamburger button
- [ ] Smooth scroll to section on click
- [ ] Active section highlighting based on scroll position

### 1.3 Blueprint Page Structure
- [ ] Create `src/pages/blueprint.astro` (EN)
- [ ] Import BlueprintLayout
- [ ] Setup main content area with ToC integration
- [ ] Add reading progress indicator bar (top of page)

---

## Phase 2: Part 1 - The Context Engineering Framework (70-75%)

### 2.1 Blueprint Hero/Introduction
- [ ] Create `src/components/blueprint/sections/BlueprintHero.astro`
- [ ] Title: "The Context Engineering Blueprint"
- [ ] Overview text explaining what this document provides
- [ ] Key principles list (educational first, generous knowledge, etc.)
- [ ] Conversion goals mention (website, webinar, email)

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
- [ ] Create `src/components/blueprint/sections/TechnicalReality.astro`
- [ ] **Visual:** Context window visualization (bucket filling with tokens)
- [ ] Content: What context window is
- [ ] Content: Why it matters (5 key points)
- [ ] Content: The revelation
- [ ] Content: Current limits table (ChatGPT-4, Claude 3.5)
- [ ] Content: Tokens explained
- [ ] Content: How LLMs work (brief)
- [ ] **Visual:** Drift explanation diagram

### 2.4 Section 1.3 - The Solution: Context Engineering Framework
- [ ] Create `src/components/blueprint/sections/TheSolution.astro`
- [ ] **Visual:** Framework overview diagram
- [ ] Content: Context Engineering definition
- [ ] Content: Not a methodology itself - explanation
- [ ] Content: Core insight about developers
- [ ] Content: Course translation value
- [ ] Content: The shift (Before/After)
- [ ] **Visual:** Developer mindset vs typical user comparison

### 2.5 Section 1.4 - The 6-Step Methodology
- [ ] Create `src/components/blueprint/sections/Methodology.astro`
- [ ] **Visual:** Workflow diagram (6 steps with feedback loops)
- [ ] Step 1: Define - with quick example
- [ ] Step 2: Research - with quick example
- [ ] Step 3: Structure - with quick example
- [ ] Step 4: Plan - detailed explanation (critical step)
- [ ] Step 5: Draft - with quick example
- [ ] Step 6: Refine - with quick example
- [ ] **Visual:** Before/After comparison (Random vs Systematic)

### 2.6 Section 1.5 - Core Operating Principle
- [ ] Create `src/components/blueprint/sections/CorePrinciple.astro`
- [ ] Content: The fundamental shift
- [ ] Content: Why preparation saves time
- [ ] Content: Developer mindset explanation
- [ ] Content: Application to content creation
- [ ] Content: ROI of upfront investment
- [ ] **Visual:** Timeline graphic (investment vs savings)

### 2.7 Section 1.6 - Practical Implementation Guide
- [ ] Create `src/components/blueprint/sections/Implementation.astro`
- [ ] **Visual:** Setup flowchart
- [ ] **Setup Phase:**
  - [ ] Create Project instruction
  - [ ] Master instructions document
  - [ ] Virtual agent instruction sets (4 agents)
  - [ ] Add to knowledge base
- [ ] **Visual:** Virtual agents diagram
- [ ] **For Each New Task:**
  - [ ] Define step with example
  - [ ] Research phase with example
  - [ ] Structure building with example
  - [ ] Plan creation (detailed) with example
  - [ ] Drafting with example
  - [ ] Refine with example
- [ ] **Ongoing Practices:** (6 techniques listed)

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
- [ ] Create `src/components/blueprint/sections/Instructor.astro`
- [ ] **Visual:** Instructor credentials timeline/infographic
- [ ] Content: 20+ years experience
- [ ] Content: Key positioning quote
- [ ] Content: Why technical background matters
- [ ] Content: Teaching philosophy
- [ ] Content: Entrepreneurial track record

### 3.2 Section 2.2 - The Course Experience
- [ ] Create `src/components/blueprint/sections/CourseExperience.astro`
- [ ] **Visual:** Course structure breakdown (5 parts with time)
- [ ] Content: Format details (4.5-5 hours)
- [ ] Content: 35% instruction, 65% hands-on
- [ ] Content: Delivery format
- [ ] Content: What 5 hours cover (5 parts detailed)
- [ ] Content: What You'll Walk Away With (5 items)
- [ ] **Visual:** ROI graphic (investment vs savings)

### 3.3 Section 2.3 - Who This Is For
- [ ] Create `src/components/blueprint/sections/TargetAudience.astro`
- [ ] **Visual:** Target audience matrix (roles × content types)
- [ ] Content: Professionals creating content regularly
- [ ] Content: Already using AI scenarios
- [ ] Content: Specific roles that benefit (6 roles)
- [ ] Content: What you need / don't need

### 3.4 Section 2.4 - What You Need
- [ ] Create `src/components/blueprint/sections/Requirements.astro`
- [ ] **Visual:** Checklist graphic
- [ ] Content: Required items (3)
- [ ] Content: Recommended items (3)
- [ ] Content: Technical skill level

---

## Phase 4: Part 3 - Next Steps (10%)

### 4.1 Section 3.1 - Learn More
- [ ] Create `src/components/blueprint/sections/LearnMore.astro`
- [ ] **Visual:** Website preview/screenshot placeholder
- [ ] Content: Website URL (aimastery.w20.dev)
- [ ] Content: What you'll find (5 items)

### 4.2 Section 3.2 - Free Webinar
- [ ] Create `src/components/blueprint/sections/FreeWebinar.astro`
- [ ] **Visual:** Webinar value proposition graphic
- [ ] Content: Register invitation
- [ ] Content: Topic and what you'll learn (4 items)
- [ ] Content: Real methodology instruction note

### 4.3 Section 3.3 - Contact & Questions
- [ ] Create `src/components/blueprint/sections/Contact.astro`
- [ ] **Visual:** Contact options with icons
- [ ] Content: Questions section
- [ ] Content: Common questions list (5 items)
- [ ] Content: Corporate training inquiries (4 items)

### 4.4 Section 3.4 - What Happens Next
- [ ] Create `src/components/blueprint/sections/NextSteps.astro`
- [ ] **Visual:** Journey map (registration to post-workshop)
- [ ] Content: If you register for workshop (4 steps)
- [ ] Content: If you attend webinar (3 steps)
- [ ] Content: Investment framing (4 points)
- [ ] Final CTA: Visit aimastery.w20.dev

---

## Phase 5: Visual Elements & Diagrams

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
- [ ] Verify dark theme matches landing page
- [ ] Gradient consistency (blue-purple)
- [ ] Typography consistency (Inter, JetBrains Mono)
- [ ] Spacing and section rhythm
- [ ] Card and component styling

### 6.2 Interactive Features
- [ ] Reading progress indicator (animated bar)
- [ ] ToC active section highlighting (scroll-based)
- [ ] Smooth scroll behavior
- [ ] ToC collapse/expand animation
- [ ] Mobile ToC drawer animation

### 6.3 Responsiveness
- [ ] Desktop layout verification (ToC sidebar + content)
- [ ] Tablet layout verification
- [ ] Mobile layout verification (ToC drawer)
- [ ] Diagram responsiveness
- [ ] Typography scaling

### 6.4 French Version
- [ ] Create `src/pages/fr/blueprint.astro`
- [ ] Add lang prop support to all components
- [ ] Create French content translations (placeholder)

### 6.5 Final Checks
- [ ] Verify page not linked from main navigation
- [ ] SEO meta tags (title, description)
- [ ] Print-friendly styles (optional)
- [ ] Performance check
- [ ] Accessibility review

---

## Current Progress

**Current Phase:** Not Started
**Next Task:** Phase 1.1 - Create Blueprint Layout

