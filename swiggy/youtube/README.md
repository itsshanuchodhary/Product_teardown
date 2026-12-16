# YouTube — From Video Discovery to Goal-Based Learning

> **Product Teardown · Consumer Product · Personalization · Product Strategy**

### The question

**How might YouTube help goal-oriented learners accomplish a learning goal rather than simply discover another video?**

---

## Executive Summary

YouTube has become a major destination for learning, combining a massive creator ecosystem with personalized discovery and increasingly structured learning experiences.

However, a learner pursuing a specific outcome — such as preparing for an exam or learning a technical skill — may still need to manually connect content across different creators, Courses, playlists, and individual videos.

### Product opportunity

> **Help users transform scattered educational content into a personalized learning journey around a specific goal.**

### Proposed solution

**YouTube Goal-Based Learning** — a lightweight learning layer where users define an objective and receive a structured journey built from relevant YouTube content.

For example:

**Goal:** `Prepare for GATE Geophysics in 6 months`

→ Mathematical Methods
→ Seismology
→ Gravity & Magnetics
→ Electrical Methods
→ Well Logging
→ Practice & Revision

The experience would combine existing YouTube content with goal tracking, progress visibility, and personalized next-step recommendations.

### Product decision

**Build — starting with a lightweight MVP.**

The MVP would focus on:

* Creating a learning goal
* Organizing relevant content around that goal
* Tracking progress
* Recommending the next topic
* Allowing users to resume where they stopped

More advanced AI-generated learning paths would be explored only after validating demand and retention impact.

### Success

The primary experiment would measure whether the experience improves **7-day learning-goal continuation**, while monitoring user satisfaction, content diversity, and broader engagement as guardrails.

---

### Case Study Framework

`User Problem → Evidence → Insight → Opportunity → Options → Trade-offs → Decision → MVP → Metrics → Experiment`

---

### Learning Journey at a Glance

![YouTube Learning Journey](assets/learning-journey.png)


## 1. Product Context

YouTube operates at the intersection of **content discovery, creator distribution, and personalized recommendations**.

For learners, the platform offers an unusually broad range of educational content — from individual explanatory videos to playlists and structured Courses.

The core viewer loop is:

```text
Need
  ↓
Discover
  ↓
Watch
  ↓
Engage
  ↓
Receive recommendations
  ↓
Watch again
```

YouTube's recommendation system uses signals such as watch history, search history, subscriptions, likes/dislikes, and viewer satisfaction to personalize what users see.

The platform also supports structured learning through **Courses**, which organize multiple videos into a learning experience.

### The product tension

YouTube is highly optimized for:

> **"What should I watch next?"**

Our product opportunity explores:

> **"What should I learn next to achieve my goal?"**

The distinction is subtle but important.

A learner may find many individually useful videos while still struggling to determine:

* What to learn first
* What to learn next
* Which content is relevant to their specific goal
* Whether they are making meaningful progress

---

## 2. Target User

### Primary Persona — Goal-Oriented Learner

**Profile**

A college student or early-career learner who uses YouTube regularly for education, exam preparation, or skill development.

### Example scenario

> **Goal:** Prepare for GATE Geophysics in 6 months.

The learner needs content covering several related topics and may use videos from multiple creators rather than following a single course.

### Goals

* Find relevant, trustworthy content quickly
* Understand what to learn next
* Build a coherent learning sequence
* Track progress toward an objective
* Resume learning without repeating previous work

### Pain Points

| Pain point                             | Consequence                                  |
| -------------------------------------- | -------------------------------------------- |
| Too much content                       | High decision effort                         |
| Difficult to judge quality beforehand  | Time spent sampling videos                   |
| Content spread across creators         | Fragmented learning                          |
| Unclear next step                      | Repeated searching                           |
| Limited goal-level progress visibility | Weak sense of achievement                    |
| Entertainment mixed with learning      | Potential distraction from the original goal |

### Job-to-be-Done

> **"When I want to achieve a specific learning goal, help me find the right content, understand what to learn next, and keep making progress without having to plan the entire journey myself."**

---

## 3. Why This User?

The opportunity is strongest for users with **recurring, multi-step learning goals** rather than one-off information searches.

For example:

**One-off query**

> "What is seismic refraction?"

versus

**Multi-step goal**

> "Prepare for GATE Geophysics."

The second user has a stronger need for:

**Structure + continuity + progress**

and therefore provides a clearer product opportunity.


## 1. Product Context

YouTube operates at the intersection of **content discovery, creator distribution, and personalized recommendations**.

For learners, the platform offers an unusually broad range of educational content — from individual explanatory videos to playlists and structured Courses.

The core viewer loop is:

```text
Need
  ↓
Discover
  ↓
Watch
  ↓
Engage
  ↓
Receive recommendations
  ↓
Watch again
```

YouTube's recommendation system uses signals such as watch history, search history, subscriptions, likes/dislikes, and viewer satisfaction to personalize what users see.

The platform also supports structured learning through **Courses**, which organize multiple videos into a learning experience.

### The product tension

YouTube is highly optimized for:

> **"What should I watch next?"**

Our product opportunity explores:

> **"What should I learn next to achieve my goal?"**

The distinction is subtle but important.

A learner may find many individually useful videos while still struggling to determine:

* What to learn first
* What to learn next
* Which content is relevant to their specific goal
* Whether they are making meaningful progress

---

## 2. Target User

### Primary Persona — Goal-Oriented Learner

**Profile**

A college student or early-career learner who uses YouTube regularly for education, exam preparation, or skill development.

### Example scenario

> **Goal:** Prepare for GATE Geophysics in 6 months.

The learner needs content covering several related topics and may use videos from multiple creators rather than following a single course.

### Goals

* Find relevant, trustworthy content quickly
* Understand what to learn next
* Build a coherent learning sequence
* Track progress toward an objective
* Resume learning without repeating previous work

### Pain Points

| Pain point                             | Consequence                                  |
| -------------------------------------- | -------------------------------------------- |
| Too much content                       | High decision effort                         |
| Difficult to judge quality beforehand  | Time spent sampling videos                   |
| Content spread across creators         | Fragmented learning                          |
| Unclear next step                      | Repeated searching                           |
| Limited goal-level progress visibility | Weak sense of achievement                    |
| Entertainment mixed with learning      | Potential distraction from the original goal |

### Job-to-be-Done

> **"When I want to achieve a specific learning goal, help me find the right content, understand what to learn next, and keep making progress without having to plan the entire journey myself."**

---

## 3. Why This User?

The opportunity is strongest for users with **recurring, multi-step learning goals** rather than one-off information searches.

For example:

**One-off query**

> "What is seismic refraction?"

versus

**Multi-step goal**

> "Prepare for GATE Geophysics."

The second user has a stronger need for:

**Structure + continuity + progress**

and therefore provides a clearer product opportunity.


## 8. Business Context

YouTube operates a multi-sided ecosystem connecting:

**Viewers ↔ Creators ↔ Advertisers**

For viewers, the platform creates value through content discovery, personalization, entertainment, education, and community.

For creators, YouTube provides distribution, audience reach, and monetization opportunities.

For advertisers, YouTube provides access to large audiences and advertising infrastructure.

### Why this opportunity matters

A goal-oriented learning experience could create value for multiple stakeholders.

**For learners**

* Less time spent deciding what to watch
* Better continuity across learning sessions
* Clearer progress toward a goal
* Easier discovery of relevant content

**For creators**

* Additional discovery opportunities for educational content
* More pathways for viewers to consume related content
* Potentially stronger repeat audiences

**For YouTube**

* Greater utility for recurring learning use cases
* More meaningful repeat visits
* Stronger personalization through explicit user goals
* Potential for deeper engagement with educational content
* Opportunity to strengthen YouTube's position in online learning

The strategic objective is therefore not simply:

> **Increase watch time.**

It is:

> **Increase meaningful, repeat learning engagement while maintaining overall viewer satisfaction.**

---

## 9. Product Metrics

### North Star Metric

## Learning Goal Continuation Rate

**Definition:** Percentage of users who start a learning goal and return to continue that goal within a defined period.

This metric is proposed specifically for the feature and is **not presented as YouTube's internal North Star metric**.

It captures whether the product is helping users establish an ongoing learning behavior rather than simply generating one additional video view.

---

### Primary Metrics

| Metric                              | What it measures                                                         |
| ----------------------------------- | ------------------------------------------------------------------------ |
| **Learning Goal Continuation Rate** | Whether users return to continue a learning goal                         |
| **Goal Completion Rate**            | Percentage of started goals reaching the user's defined completion state |
| **Learning Sessions / User**        | Frequency of learning sessions                                           |
| **Next-Topic CTR**                  | Whether users engage with the recommended next step                      |
| **Learning Content Completion**     | Engagement with selected educational content                             |

---

### Secondary Metrics

* Learning-goal creation rate
* Content save rate
* Course/video continuation rate
* Return-session frequency
* Time between learning sessions
* Relevant-content engagement
* User-reported satisfaction

---

## 10. Guardrail Metrics

Optimizing learning engagement should not unintentionally damage the broader YouTube experience.

### Viewer

* Overall satisfaction
* Session abandonment
* Recommendation satisfaction
* Content diversity

### Creator

* Distribution across creators
* Creator concentration
* Educational content exposure

### Platform

* Overall engagement
* Long-term retention
* Monetization-related metrics

The principle is:

> **Improve goal-oriented learning without turning YouTube into a rigid learning platform or degrading its broader discovery ecosystem.**

---

## 11. Strategic Trade-off

A more structured learning experience could increase learning continuity, but excessive structure could reduce one of YouTube's strongest characteristics:

> **Serendipitous discovery.**

Therefore, the product should remain **optional**.

A learner who wants a structured goal can activate it.

A viewer who simply wants to browse should continue experiencing normal YouTube.

This gives us a key product principle:

> **Structure when the user has a goal; freedom when the user wants to explore.**


## 12. Competitive Analysis

The competitive set reveals an important distinction:

> **YouTube has an exceptional content-discovery advantage, while dedicated learning platforms generally provide stronger structure, progression, and assessment.**

### Competitive landscape

| Dimension               | YouTube       | Coursera      | Khan Academy  | Udemy  |
| ----------------------- | ------------- | ------------- | ------------- | ------ |
| Content breadth         | **Very High** | High          | High          | High   |
| Open creator ecosystem  | **Very High** | Low           | Low           | Medium |
| Discovery               | **Very High** | Medium        | Medium        | Medium |
| Structured learning     | Medium        | **Very High** | **Very High** | High   |
| Progress tracking       | Medium        | High          | **Very High** | High   |
| Assessment / practice   | Medium        | High          | **Very High** | High   |
| Learning credentials    | Low           | **Very High** | Low           | High   |
| Cross-creator discovery | **Very High** | Medium        | Low           | Medium |

*Ratings are qualitative product-analysis judgments, not benchmark measurements.*

---

### YouTube

YouTube already supports structured **Courses** for eligible creators. Courses organize at least three videos into a learning experience and are specifically designed to teach a subject or skill.

**Strengths**

* Massive content ecosystem
* Strong discovery
* Large creator base
* Flexible content formats
* Personalized recommendations
* Existing structured Courses

**Opportunity**

Courses are generally created around a creator's own curriculum. Our opportunity is different:

> **Personalize a learning journey around the learner's goal, potentially combining content across creators and formats.**

---

### Coursera

Coursera focuses heavily on structured learning through courses, projects, certificates, and degree pathways. It partners with universities and companies and offers learning experiences designed around skill and career development.

**Strengths**

* Structured curricula
* Professional learning pathways
* Credentials
* University/company partnerships
* Career-oriented learning

**YouTube advantage**

YouTube has a much broader open-content and creator ecosystem, allowing users to discover content beyond a predefined course catalog.

---

### Khan Academy

Khan Academy is built around a **mastery-learning** approach. Learners can work through units, practice skills, take assessments, and track progress toward mastery goals.

**Strengths**

* Strong pedagogical structure
* Practice and assessment
* Skill-level progression
* Mastery tracking
* Clear learning goals

**YouTube advantage**

YouTube offers dramatically broader content and creator diversity.

**Khan Academy advantage**

It has a much more explicit connection between learning activity and demonstrated mastery.

---

### Udemy

Udemy is primarily a large course marketplace where learners can select structured courses around specific skills.

**Strengths**

* Large course catalog
* Structured courses
* Skill-oriented learning
* Progress through individual courses

**YouTube advantage**

YouTube's content is not restricted to predefined paid courses and offers a much broader range of free, creator-driven content.

---

## 13. Competitive Insight

The competitive landscape suggests that YouTube does **not** need to become another Coursera or Khan Academy.

Those platforms already have strong advantages in:

**Curriculum → Practice → Assessment → Mastery**

YouTube's strongest advantage is different:

**Massive content → Discovery → Personalization → Creator diversity**

### Strategic opportunity

> **Combine YouTube's discovery advantage with a lightweight layer of learning structure.**

That means we should not build:

❌ Another course marketplace
❌ A full LMS
❌ A certification platform
❌ A replacement for classroom learning

Instead, we should build:

### **Goal-oriented orchestration on top of YouTube's existing ecosystem.**

---

## 14. Competitive Positioning

```text
                    HIGH STRUCTURE
                         ↑
                         │
              Khan       │      Coursera
              Academy    │
                         │
                         │
                         │
                         │
                         │
                         │          Udemy
                         │
                         │
                         │
                         │
                         └────────────────────→
                         HIGH DISCOVERY
                              YouTube
```

### Strategic position

YouTube can occupy a differentiated position:

> **High discovery + personalized learning structure**

rather than competing directly on:

> **Highly controlled curriculum + formal credentials**


## 15. Product Opportunities

Based on the user journey and competitive analysis, I identified three potential ways to improve goal-oriented learning on YouTube.

The solutions intentionally vary in **scope, user value, and implementation complexity**.

---

## Option A — Goal-Based Learning Path

### Concept

Allow users to define a learning objective and receive a structured journey built from relevant YouTube content.

### Example

**Goal:** `Prepare for GATE Geophysics in 6 months`

```text id="j3j9qv"
Mathematical Methods
        ↓
Seismology
        ↓
Gravity & Magnetics
        ↓
Electrical Methods
        ↓
Well Logging
        ↓
Practice & Revision
```

Each stage can surface relevant:

* Courses
* Playlists
* Individual videos
* Creators

### User value

The user no longer needs to manually determine the entire sequence.

### Potential upside

* High personalization
* Strong goal alignment
* Cross-creator discovery
* Potentially strong long-term learning continuity

### Key risk

Automatically determining an appropriate learning sequence is difficult. Poor recommendations could reduce trust.

---

## Option B — Goal Mode

### Concept

Let users temporarily tell YouTube what they are trying to accomplish.

Example:

> **Goal Mode: GATE Preparation**

During Goal Mode, recommendations become more focused on the selected learning objective.

### Example

Instead of:

**Machine Learning video**

→ Gaming
→ Shorts
→ Music
→ Another ML video

Goal Mode could prioritize:

**Machine Learning video**

→ Related concept
→ Prerequisite
→ Practice problem
→ Advanced concept

### User value

Reduces distraction and makes the current session more goal-oriented.

### Potential upside

* Relatively lightweight product intervention
* Builds on existing recommendation infrastructure
* Easy for users to activate/deactivate

### Key risk

Too much goal filtering could reduce the serendipitous discovery that makes YouTube valuable.

---

## Option C — Learning Progress Layer

### Concept

Add a lightweight progress layer to existing YouTube learning behavior.

Example:

### `GATE Geophysics`

**Progress: 42%**

```text id="v7p4ck"
✓ Mathematical Methods
✓ Basic Seismology
✓ Gravity Fundamentals
→ Seismic Refraction
○ Magnetics
○ Well Logging
```

The system recommends the next relevant topic based on the user's progress.

### User value

Makes progress visible and reduces the effort required to decide what to do next.

### Potential upside

* Lower complexity than a full AI learning path
* Builds on existing content
* Easy to measure
* Creates a foundation for future personalization

### Key risk

Progress based only on content consumption may create a false sense of mastery.

Therefore, the product should communicate:

> **"Content completed"**

rather than automatically claiming:

> **"Topic mastered."**

---

## 16. Comparison

| Dimension                 | Goal-Based Path | Goal Mode | Progress Layer |
| ------------------------- | --------------: | --------: | -------------: |
| User value                |        **High** |      High |           High |
| Personalization           |        **High** |      High |         Medium |
| Implementation complexity |            High |    Medium |        **Low** |
| Experimentability         |          Medium |  **High** |       **High** |
| Risk                      |            High |    Medium |            Low |
| Strategic upside          |   **Very High** |      High |    Medium–High |

### Initial assessment

**Goal-Based Learning Path** has the highest long-term upside.

**Goal Mode** provides a relatively lightweight way to test goal-oriented recommendations.

**Learning Progress Layer** is the easiest starting point and can provide infrastructure for more sophisticated experiences later.

---

## 17. Product Strategy

These options do not necessarily need to compete permanently.

They can form a product evolution:

```text id="u8f2gc"
Phase 1
Learning Progress
     ↓
Phase 2
Goal Mode
     ↓
Phase 3
Goal-Based Learning Path
```

This allows YouTube to validate the underlying behavior before investing in the most complex solution.


## 18. RICE Prioritization

To prioritize the three opportunities, I used the **RICE framework**:

> **RICE = Reach × Impact × Confidence ÷ Effort**

Because YouTube's internal user and engineering data is unavailable, these scores are **assumption-based estimates for strategic prioritization**, not claims about YouTube's actual internal metrics.

### Scoring assumptions

* **Reach:** Relative number of target users affected
* **Impact:** Expected effect on the identified user problem
* **Confidence:** Confidence in the estimated impact
* **Effort:** Relative product and engineering complexity

### Prioritization

| Opportunity                  | Reach | Impact | Confidence | Effort |     RICE |
| ---------------------------- | ----: | -----: | ---------: | -----: | -------: |
| **Learning Progress Layer**  |     6 |    2.5 |       0.90 |      3 | **4.50** |
| **Goal Mode**                |     8 |    2.5 |       0.80 |      5 | **3.20** |
| **Goal-Based Learning Path** |     7 |    3.0 |       0.75 |      8 | **1.97** |

### Result

## 🥇 Priority 1 — Learning Progress Layer

The Progress Layer receives the highest RICE score because it combines:

* Meaningful user value
* High confidence
* Relatively low implementation complexity
* Strong experimentability

It also creates a foundation for more sophisticated goal-based experiences.

---

## 🥈 Priority 2 — Goal Mode

Goal Mode has strong reach and potentially significant impact, but requires greater changes to the recommendation experience.

It should be explored after validating that users actually value goal-oriented recommendations.

---

## 🥉 Priority 3 — Goal-Based Learning Path

The Learning Path has the **highest strategic upside**, but also the highest uncertainty and implementation complexity.

Its success depends on reliably determining:

* Relevant topics
* Appropriate sequencing
* Content quality
* Cross-creator relationships
* User-specific difficulty

Therefore, I would not make it the initial MVP.

---

## 19. Product Decision

### Build first: **Learning Progress Layer**

The MVP should focus on:

```text id="u9q0qj"
Create Goal
    ↓
Track Progress
    ↓
Show Next Topic
    ↓
Resume Learning
```

Once this behavior is validated, the product can progressively introduce:

```text id="u8c5qf"
Progress Layer
     ↓
Goal Mode
     ↓
Personalized Learning Path
```

### Why this decision?

The goal is not to build the most impressive feature first.

The goal is to **reduce uncertainty with the smallest meaningful product intervention**.

> **Validate the behavior before building the intelligence.**


## 20. Final Recommendation

### Build: **YouTube Learning Goals**

The first version should introduce a lightweight **Learning Progress Layer** that helps users organize educational content around a goal and continue from where they stopped.

The product should not attempt to become a full learning management system.

Instead, it should add a small layer of structure on top of YouTube's existing content and recommendation ecosystem.

---

## 21. MVP Experience

### Step 1 — Create a Goal

The user selects or enters a learning objective.

**Example:**

> `Prepare for GATE Geophysics`

Optional:

> `Target: 6 months`

---

### Step 2 — Define the Learning Scope

The user can select broad topics or allow YouTube to suggest an initial structure.

**Example:**

```text id="3ex7z7"
GATE Geophysics
│
├── Mathematical Methods
├── Seismology
├── Gravity
├── Magnetics
├── Electrical Methods
└── Well Logging
```

The initial structure should be editable by the user.

---

### Step 3 — Discover Relevant Content

The product surfaces relevant:

* Videos
* Playlists
* Courses
* Creators

The user remains in control of what they choose to watch.

---

### Step 4 — Track Progress

The Learning Goal page shows:

> **GATE Geophysics — 42% progress**

with topic-level status:

```text id="f43yq3"
✓ Mathematical Methods
✓ Seismology Fundamentals
→ Seismic Refraction
○ Gravity
○ Magnetics
○ Electrical Methods
```

Progress should represent **content completion**, not automatically imply mastery.

---

### Step 5 — Recommend the Next Topic

After completing a topic, the system surfaces:

> **Recommended next step**

with an explanation of why it is relevant.

Example:

> **Next: Seismic Refraction**

> Continue because it builds on the concepts you completed in Seismology Fundamentals.

---

### Step 6 — Resume Learning

When the user returns:

> ### Continue Learning
>
> **GATE Geophysics — 42% complete**
>
> Next: **Seismic Refraction**
>
> **Continue →**

This reduces the friction between opening YouTube and starting the next useful activity.

---

## 22. MVP Feature Scope

### Must Have

* Create learning goal
* Set optional target date
* Define/edit learning topics
* Discover relevant content
* Track content completion
* Display goal progress
* Recommend next topic
* Resume previous learning session

### Should Have

* Save useful content
* Mark topic as complete
* Adjust learning sequence
* User feedback on relevance

### Future Scope

* AI-generated learning paths
* Adaptive difficulty
* Knowledge-gap detection
* AI explanations
* Personalized assessments
* Mastery tracking

### Out of Scope

* Formal certification
* Full LMS functionality
* Teacher replacement
* Guaranteed learning outcomes
* Autonomous curriculum creation

---

## 23. Product Principles

### 1. User control

The learner can edit, reorder, skip, or replace recommendations.

### 2. Content-first

Use YouTube's existing content ecosystem rather than creating a separate content catalog.

### 3. Progress, not false mastery

Watching a video does not mean a user has mastered a concept.

### 4. Optional structure

Users who want normal YouTube discovery should not be forced into the learning experience.

### 5. Minimize friction

The feature should make continuing a learning goal easier, not create another complicated workflow.

---

## 24. Why Start With This MVP?

The Learning Progress Layer lets us validate three important assumptions:

### Assumption 1

Users want to organize YouTube content around explicit learning goals.

### Assumption 2

Visible progress increases the likelihood of returning to the same learning goal.

### Assumption 3

Users value guidance about what to learn next.

If these assumptions are validated, YouTube can justify progressively adding:

**Goal Mode → Personalized Learning Paths → Adaptive Learning Assistance**

This creates a staged product strategy instead of committing immediately to a complex AI system.


## 25. Experiment Design

### Core hypothesis

> **Goal-oriented learners who receive visible progress and next-step guidance will be more likely to return and continue their learning journey than comparable users using the standard YouTube experience.**

---

## 26. Experiment

### A/B Test

| Group         | Experience                                            |
| ------------- | ----------------------------------------------------- |
| **Control**   | Existing YouTube learning experience                  |
| **Treatment** | Existing experience + Learning Goals / Progress Layer |

The experiment should target users who demonstrate meaningful educational intent rather than the entire YouTube user base.

### Eligibility signals could include:

* Repeated educational searches
* Sustained engagement with educational content
* Course or playlist usage
* Repeated viewing around the same topic

These signals would be validated during experiment design rather than treated as fixed eligibility rules.

---

## 27. Primary Success Metric

### **7-Day Learning Goal Continuation Rate**

**Definition:**

> Percentage of users who create or enter a learning goal and return to continue that goal within seven days.

### Why this metric?

The product hypothesis is about **continuity**, not simply increasing individual video views.

A successful experience should encourage:

```text id="k2d4e8"
Learning Session
      ↓
Progress
      ↓
Return
      ↓
Continue
      ↓
Progress
```

---

## 28. Secondary Metrics

### Engagement

* Learning sessions per user
* Goal continuation rate
* Next-topic click-through rate
* Content completion rate
* Learning-goal revisit rate

### Product adoption

* Learning-goal creation rate
* Percentage of eligible users starting a goal
* Progress-page engagement
* Resume-learning CTR

### Retention

* 7-day learning retention
* 30-day learning retention
* Repeat learning sessions per user

---

## 29. Guardrail Metrics

A successful learning feature should not damage YouTube's broader product experience.

### User

* Overall satisfaction
* Session abandonment
* Recommendation satisfaction

### Content ecosystem

* Creator diversity
* Content diversity
* Distribution concentration

### Platform

* Overall engagement
* Broader user retention
* Monetization-related metrics

The experiment should therefore optimize for:

> **Meaningful learning continuity without sacrificing overall viewer satisfaction or content diversity.**

---

## 30. Instrumentation

Before launching the experiment, the following events should be measurable:

| Event                     | Purpose                           |
| ------------------------- | --------------------------------- |
| `goal_created`            | Measure feature adoption          |
| `goal_viewed`             | Measure engagement                |
| `topic_started`           | Measure learning progression      |
| `topic_completed`         | Measure progress                  |
| `next_topic_clicked`      | Measure recommendation usefulness |
| `goal_resumed`            | Measure return behavior           |
| `goal_completed`          | Measure end-to-end outcome        |
| `content_saved`           | Measure intent                    |
| `goal_feedback_submitted` | Measure user perception           |

This event model allows the team to analyze the full funnel:

```text id="s7drqf"
Eligible User
     ↓
Goal Created
     ↓
Topic Started
     ↓
Topic Completed
     ↓
Goal Resumed
     ↓
Goal Completed
```

---

## 31. Decision Framework

After the experiment, I would use a simple decision matrix.

### Scale

If:

* Primary metric improves meaningfully
* Secondary engagement improves
* Satisfaction remains healthy
* No major ecosystem guardrail is harmed

→ **Expand the feature**

### Iterate

If:

* Adoption is strong
* Users engage with the feature
* Retention impact is weak

→ **Investigate the learning journey and improve the experience**

### Stop / Reconsider

If:

* Users do not adopt the feature
* Continuation does not improve
* Satisfaction declines
* Ecosystem guardrails deteriorate

→ **Do not scale; revisit the underlying hypothesis**

---

## 32. Expected Learning

The first experiment is not only about proving the feature works.

It should answer:

1. **Do users want explicit learning goals on YouTube?**
2. **Does visible progress change return behavior?**
3. **Do users value next-topic recommendations?**
4. **Does structured learning complement or compete with normal discovery?**

These answers determine whether YouTube should invest in the more ambitious **Goal Mode** and **AI-powered Learning Path** concepts.

---

## 33. Final Product Thesis

> **YouTube does not need to become a traditional learning platform. Its opportunity is to combine its unmatched content discovery ecosystem with lightweight, user-controlled learning structure.**

The first step is not an AI tutor.

It is:

**Goal → Progress → Next Step → Return**

If that loop works, more sophisticated personalization can be built on top of it.


---

## Sources

* [YouTube Help — How YouTube recommendations work](https://support.google.com/youtube/answer/16089387)
* [YouTube Help — Courses on YouTube](https://support.google.com/youtube/answer/15128409)
* [Coursera — About Coursera](https://www.coursera.org/about)
* [Khan Academy — Resources for Students](https://www.khanacademy.org/resources/students/students/resources-for-students/a/getting-started-with-khan-academy)

### Research note

This case study combines publicly available product information with **PM assumptions and qualitative analysis**.

Any RICE scores, metric targets, user assumptions, and experiment parameters are **proposed for this case study and are not presented as proprietary YouTube data**.
