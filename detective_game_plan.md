# The Detective's Journal - Solo Development Plan

## Project Overview
**Game Name:** The Detective's Journal  
**Genre:** Single-player mobile text-based detective game with TTRPG elements  
**Target Audience:** Narrative puzzle lovers, TTRPG fans, casual mobile gamers  
**Tech Stack:** Godot + GDScript + AI-assisted development  

## Development Phases

### Phase 1: Validate the Core Concept (1-2 weeks)

#### Paper Prototype Creation
- **Goal:** Test core gameplay loop without coding
- **Time Investment:** 2-3 hours to write, 2-3 hours to test
- **Materials Needed:**
  - A few sheets of paper
  - Two dice (or dice app)
  - Pen/pencil

#### Paper Prototype Structure
```
CHARACTER SHEET
- Observation: +2
- Rhetoric: +1
- [Add third stat if needed]

CASE: The Missing Café Regular
Scene 1: Initial briefing
Scene 2-4: Investigation choices (2-3 options each)
Scene 5: Resolution based on clues gathered
```

#### Sample Case Outline
**Setup:** "Mrs. Chen's regular customer, Dr. Adams, hasn't been in for coffee all week. She's worried."

**Investigation Options:**
1. Interview café staff (Rhetoric roll - difficulty 12)
2. Check Dr. Adams' apartment building (Observation roll - difficulty 10)
3. Visit the local hospital (automatic success, different clue)
4. Search social media/public records (Observation roll - difficulty 14)

**Success Metrics:** Testers want to play another case immediately

#### Monetization Decision
Research and decide between:
- **Premium:** $2-5 upfront, all cases included
- **Freemium:** Free first case, $1-2 per additional case pack
- **Subscription:** Monthly access to growing case library

### Phase 2: Technical Foundation (2-3 weeks)

#### Development Environment Setup
- [ ] Install Godot Engine
- [ ] Configure Aider integration
- [ ] Set up Git repository
- [ ] Create basic project structure

#### Core Systems Implementation
- [ ] Character stats system (2-3 stats, modifiers)
- [ ] Dice rolling mechanics with stat bonuses
- [ ] Choice tracking and consequence system
- [ ] Basic save/load functionality
- [ ] Scene management for cases

#### UI Framework
- [ ] Journal-style main interface
- [ ] Mobile-optimized text display
- [ ] Page navigation system
- [ ] Placeholder art integration

### Phase 3: Vertical Slice (3-4 weeks)

#### Complete Case Development
- [ ] Implement paper prototype case in Godot
- [ ] Add all gameplay mechanics
- [ ] Create 30-45 minutes of polished content
- [ ] Multiple playtesting passes

#### Art Asset Pipeline
- [ ] Establish AI art style guidelines
- [ ] Generate key visual assets:
  - Character portraits (2-3)
  - Location sketches (2-3)
  - Journal UI elements
  - Background textures
- [ ] Ensure visual consistency

### Phase 4: Testing & Iteration (2-3 weeks)

#### Internal Testing
- [ ] Complete multiple playthroughs
- [ ] Test all choice branches
- [ ] Mobile device testing (iOS & Android)
- [ ] Performance optimization

#### External Feedback
- [ ] Test with 5-10 target audience members
- [ ] Post in relevant communities:
  - r/gamedev
  - r/DetectiveGames  
  - r/solo_roleplaying
  - Indie game Discord servers
- [ ] Document feedback and iterate

### Phase 5: Pre-Launch Preparation (2-4 weeks)

#### Platform Setup
- [ ] Apple Developer account ($99/year)
- [ ] Google Play Developer account ($25 one-time)
- [ ] App store listings and assets

#### Marketing Foundation
- [ ] Social media presence (Twitter/X)
- [ ] Development blog/documentation
- [ ] Community engagement in detective game spaces
- [ ] Screenshot/trailer creation

#### Technical Polish
- [ ] Analytics integration (basic progression tracking)
- [ ] App Store Optimization (ASO)
- [ ] Multi-device testing
- [ ] Final bug fixes

## Immediate Action Items (This Week)

### Tonight
- [ ] Write paper prototype case (2-3 pages maximum)
- [ ] Keep it simple: 4-5 scenes, clear choice consequences

### This Weekend  
- [ ] Test paper prototype with 2-3 people
- [ ] Use actual dice for rolls
- [ ] Take notes on what works/doesn't work

### Early Next Week
- [ ] Research monetization models of similar games
- [ ] Make final decision on pricing strategy
- [ ] This affects UI and content structure decisions

### Mid-Week
- [ ] Set up Godot project structure
- [ ] Initialize Git repository
- [ ] Begin core systems coding

## Success Metrics by Phase

- **Phase 1:** Paper prototype gets positive feedback, monetization decided
- **Phase 2:** Core systems functional, can save progress and roll dice
- **Phase 3:** Complete playable case taking 30-45 minutes
- **Phase 4:** External testers finish case and request more content
- **Phase 5:** Ready for app store submission or beta testing

## Budget Considerations

- Apple Developer Program: $99/year
- Google Play Console: $25 one-time
- Art tools/assets (optional): $50-100
- **Total upfront investment: ~$200**

## Risk Mitigation Strategies

### Content Creation Bottleneck
- Start with shorter cases (20-30 minutes)
- Create reusable narrative templates
- Focus on quality over quantity initially

### Mobile UX Challenges
- Test on actual devices early and often
- Design for thumb navigation
- Break up text with visual elements

### AI Art Consistency
- Establish clear style guidelines upfront
- Generate art in batches with same prompts
- Budget time for manual touchups

## Key Technical Decisions

### Why Godot + GDScript?
- ✅ AI-friendly Python-like syntax
- ✅ Fast iteration (no compilation)
- ✅ Excellent 2D tools for UI
- ✅ Free with no licensing fees
- ✅ Streamlined mobile export

### Content Architecture
- Use JSON or Godot resources for case data
- Separate narrative content from code
- Enable future non-programmer content creation
- Plan for localization from the start

## Community & Marketing Strategy

### Target Communities
- Detective/mystery game enthusiasts
- TTRPG players (especially solo RPG community)
- Interactive fiction fans
- Mobile puzzle game players

### Content Marketing
- Document development process
- Share interesting detective case writing tips
- Engage with existing detective game discussions
- Consider dev logs on YouTube/TikTok

---

## Notes & Reminders

**Remember:** The paper prototype is your most important step. It will save weeks of development time and ensure you're building something people actually want to play.

**Engineering Mindset:** Think of the paper prototype as "unit testing" your game design before writing the actual game.

**Time Management:** Each phase has specific deliverables. Don't move to the next phase until the current one's success metrics are met.

**Scope Control:** Start small, polish thoroughly, then expand. Better to have one amazing case than three mediocre ones.