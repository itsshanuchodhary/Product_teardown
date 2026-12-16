# Swiggy --- Increasing Repeat Orders

> **Product Teardown · Marketplace · Growth · Retention**

### The question

**How might Swiggy turn successful food-delivery experiences into repeat
ordering habits without relying primarily on discounts?**

------------------------------------------------------------------------

## Executive Summary

Swiggy operates a multi-sided convenience platform connecting consumers,
restaurant partners, and delivery partners. Its Food Delivery
marketplace lets users discover restaurants, browse menus, order, pay,
and track deliveries. Swiggy has also expanded into adjacent convenience
categories such as Instamart and Dineout. [Swiggy --- Our
Businesses](https://www.swiggy.com/corporate/our-business/)

For consumers, the core Food Delivery journey is simple:

`Discover → Order → Receive → Repeat`

However, the long-term product challenge is more complex than completing
an individual transaction.

A food-delivery platform must consistently balance:

-   Customer convenience
-   Restaurant selection and quality
-   Delivery reliability
-   Order economics
-   Repeat usage

### Product opportunity

> **Turn successful transactions into low-friction, repeatable ordering
> habits.**

### Proposed solution

**Smart Reorder** --- a personalized experience that surfaces
high-probability repeat orders at the moment a user is likely to need
them.

For example:

> **Your usual Friday dinner?**\
> Biryani from your favorite restaurant\
> **Order Again →**

Instead of forcing the user through:

`Search → Restaurant → Menu → Item → Cart`

the product reduces the journey to:

`Recommendation → Confirm → Order`

### Product decision

**Build --- starting with Smart Reorder.**

The initial MVP would:

-   Identify frequently repeated orders
-   Surface relevant reorder suggestions
-   Verify current availability and pricing
-   Allow users to modify the order
-   Require explicit confirmation before checkout

### Success

The primary experiment would measure **repeat-order conversion**, while
monitoring retention, cancellations, customer satisfaction, restaurant
diversity, and contribution economics as guardrails.

------------------------------------------------------------------------

### Case Study Framework

`Marketplace → User Problem → Growth Loops → Retention → Opportunities → RICE → Decision → MVP → Experiment`

------------------------------------------------------------------------

---

### The Repeat-Order Loop

![Swiggy Repeat Order Loop](assets/repeat-order-loop.png)

---

## 1. Marketplace Context

Swiggy is a consumer-first convenience platform delivered through a
unified app. Its Food Delivery marketplace connects consumers with
restaurant listings and menus, while restaurant partners prepare orders
and delivery partners complete deliveries. [Swiggy --- Our
Businesses](https://www.swiggy.com/corporate/our-business/)

### Three-sided marketplace

**Consumers ↔ Restaurant Partners ↔ Delivery Partners**

Each side has a different objective.

  -----------------------------------------------------------------------
  Stakeholder                         Primary need
  ----------------------------------- -----------------------------------
  **Consumers**                       Choice, convenience, price,
                                      reliability

  **Restaurants**                     Orders, visibility, customer reach,
                                      profitable economics

  **Delivery Partners**               Earnings, order density, efficient
                                      utilization

  **Swiggy**                          User growth, order frequency,
                                      retention, sustainable marketplace
                                      economics
  -----------------------------------------------------------------------

This creates a fundamental product-management challenge:

> **Improving one side of the marketplace can affect the experience and
> economics of the others.**

For example:

**More orders**

→ Higher delivery demand

→ Greater pressure on delivery capacity

→ Potentially longer ETAs

If the marketplace cannot scale supply efficiently, demand growth can
hurt customer experience.

Similarly:

**More restaurants**

→ More selection

→ Potentially more choice

→ But also greater decision effort and more fragmented demand.

Therefore, Swiggy's product decisions need to optimize the **health of
the marketplace**, not just individual user actions.

------------------------------------------------------------------------

## 2. Core Product Loop

``` text
Food Need
   ↓
Discover / Search
   ↓
Evaluate Restaurants
   ↓
Place Order
   ↓
Restaurant Preparation
   ↓
Delivery
   ↓
Successful Experience
   ↓
Trust
   ↓
Repeat Order
```

The key retention transition is:

> **Successful transaction → trust → habit → repeat order**

A discount can influence an individual transaction.

A reliable experience can influence future behavior.

------------------------------------------------------------------------

## 3. Target User

### Primary Persona --- Convenience-Seeking Urban User

**Profile**

A college student or young professional who frequently orders food and
values convenience over spending significant time deciding what to eat.

### Typical scenario

> **8:00 PM --- Hungry after a long day**

The user opens Swiggy and wants:

> **"Something good, reasonably priced, and reliably delivered."**

### Goals

-   Decide quickly
-   Find trustworthy restaurants
-   Understand the final cost
-   Receive the order within the expected time
-   Easily reorder meals they enjoyed

### Frustrations

  Pain point                User consequence
  ------------------------- --------------------------------
  Too many options          Decision fatigue
  Unclear quality           Ordering uncertainty
  Delivery uncertainty      Reduced trust
  Unexpected final cost     Checkout friction
  Poor first experience     Lower likelihood of reordering
  Reordering takes effort   Lost repeat-order opportunity

------------------------------------------------------------------------

## 4. Job-to-be-Done

> **"When I need food, help me quickly choose something I trust and make
> it easy to order again when I find something I like."**

This is important because the user's problem is not simply:

> **"I need more restaurants."**

It is:

> **"I need confidence and convenience when deciding what to order."**

------------------------------------------------------------------------

## 5. Why This User Segment?

For a retention-focused product analysis, frequent users are
particularly valuable because they already demonstrate recurring
food-delivery behavior.

The opportunity is to reduce friction in a behavior that already exists:

**Need → Order → Satisfaction → Repeat**

rather than trying to manufacture an entirely new use case.

This makes repeat ordering a useful area for product experimentation.

------------------------------------------------------------------------

## 6. User Journey

Consider a frequent Swiggy user deciding what to eat on a typical
evening.

### Current journey

``` text
Food Need
    ↓
Open Swiggy
    ↓
Browse / Search
    ↓
Compare Restaurants
    ↓
Review Price + ETA
    ↓
Select Restaurant
    ↓
Customize Order
    ↓
Checkout
    ↓
Track Delivery
    ↓
Receive Order
    ↓
Evaluate Experience
    ↓
Reorder / Search Again
```

### Journey analysis

  -----------------------------------------------------------------------
  Stage             User goal         Current behavior  Potential
                                                        friction
  ----------------- ----------------- ----------------- -----------------
  **1. Need**       Decide what to    Opens Swiggy      Decision may be
                    eat                                 undefined

  **2. Discovery**  Find suitable     Search, browse,   Too many choices
                    food              recommendations   

  **3. Evaluation** Assess restaurant Ratings, price,   Quality
                                      ETA, menu         uncertainty

  **4. Checkout**   Complete order    Review cart and   Fees /
                                      final price       modifications

  **5. Waiting**    Receive food      Track delivery    ETA uncertainty

  **6. Delivery**   Get expected      Receives food     Quality/order
                    order                               issues

  **7. Post-order** Decide whether to Rate, reorder,    Previous
                    return            browse            preference may
                                                        not be surfaced
                                                        at the right
                                                        moment
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 7. Where the Experience Breaks

### Problem 1 --- Decision fatigue

A user may have hundreds of restaurants available.

More choice does not always mean a better experience.

The user still needs to answer:

> **"What should I order right now?"**

### Problem 2 --- Quality uncertainty

Before ordering, users cannot fully observe:

-   Taste
-   Portion size
-   Freshness
-   Packaging quality

They rely on indirect signals such as:

-   Ratings
-   Reviews
-   Photos
-   Restaurant reputation
-   Previous experience

This makes **trust** an important part of the product.

### Problem 3 --- Delivery uncertainty

The user is making a promise trade-off:

> **"If I order this, when will I actually receive it?"**

A significant gap between expected and actual delivery can damage trust
even when the food itself is good.

### Problem 4 --- Repeat-order friction

Suppose a user had a successful experience:

``` text
Good food
   ↓
On-time delivery
   ↓
Satisfied user
```

The next time they need food, they may still have to:

``` text
Open app
   ↓
Search
   ↓
Find restaurant
   ↓
Browse menu
   ↓
Select item
   ↓
Customize
   ↓
Checkout
```

This creates an important product opportunity:

> **A known-good decision should require less effort the second time.**

------------------------------------------------------------------------

## 8. Key Product Insight

### **The best restaurant discovery experience may not be the same as the best repeat-order experience.**

For a new user:

> **"Help me discover."**

For an existing user:

> **"Help me decide quickly."**

For a satisfied repeat user:

> **"Help me get what I already know I like."**

Therefore, the product should not treat every Swiggy session
identically.

### User intent changes over time

``` text
New User
   ↓
Discovery
   ↓
First Order
   ↓
Successful Experience
   ↓
Preference Formation
   ↓
Repeat Intent
   ↓
Low-Friction Reorder
```

This creates a strong opportunity for **contextual personalization**.

------------------------------------------------------------------------

## 9. Opportunity Statement

### How might we...

> **Reduce the effort required for frequent users to reorder meals they
> are likely to want, while preserving discovery and user choice?**

### Product principles

1.  **Predict, don't assume.**
2.  **Recommend, don't automatically order.**
3.  **Make confirmation explicit.**
4.  **Preserve discovery.**
5.  **Respect current availability and pricing.**
6.  **Optimize for long-term retention, not one-time clicks.**

------------------------------------------------------------------------

## 10. Growth & Retention Loops

Swiggy's growth is influenced by several interconnected loops rather
than a single acquisition funnel.

The most important loop for this teardown is:

> **Successful order → trust → repeat usage → higher order frequency**

### 10.1 Core Retention Loop

``` text
Food Need
    ↓
Order
    ↓
Successful Delivery
    ↓
Positive Experience
    ↓
Trust
    ↓
Repeat Order
    ↓
Higher Frequency
    ↓
Stronger Habit
    ↓
Future Order
```

The key insight is that **retention is created after the transaction**,
not only during acquisition.

A promotion may encourage a user to place an order.

A consistently reliable experience can give the user a reason to return
without requiring the same promotional incentive every time.

### 10.2 Marketplace Growth Loop

``` text
More Users
    ↓
More Orders
    ↓
More Restaurant Demand
    ↓
More Restaurant Participation
    ↓
Greater Selection
    ↓
Better Consumer Choice
    ↓
More Users
```

However, this loop only works if supply remains useful and service
quality remains healthy.

Simply adding restaurants does not automatically create value.

The relevant question is:

> **Are users finding restaurants that match their needs in their
> location, price range, cuisine preference, and expected delivery
> time?**

### 10.3 Delivery Density Loop

``` text
More Orders in an Area
        ↓
Higher Order Density
        ↓
Better Delivery Utilization
        ↓
Potentially Better Delivery Economics
        ↓
Better Availability / Service
        ↓
Higher User Value
        ↓
More Orders
```

This highlights why marketplace density can be strategically important.

The goal is not simply to maximize the number of orders.

It is to create **efficient order density while maintaining service
quality**.

### 10.4 Reorder Loop

A successful order can create a much shorter path for the next
transaction.

``` text
First Order
    ↓
Good Experience
    ↓
Restaurant Preference
    ↓
Reorder
    ↓
Less Decision Effort
    ↓
Higher Ordering Frequency
```

This is the loop our product opportunity targets.

### 10.5 Membership / Ecosystem Loop

Swiggy One is a cross-offering membership program with benefits
including discounts, promotions, and free delivery on select orders.
[Swiggy --- Delivering for
Everyone](https://www.swiggy.com/corporate/delivering-for-everyone/)

``` text
Frequent User
    ↓
Membership Value Increases
    ↓
Joins / Renews Membership
    ↓
Lower Perceived Ordering Friction
    ↓
More Platform Usage
    ↓
Higher Membership Value
```

Swiggy's unified platform also spans Food Delivery, Instamart, Dineout
and other convenience offerings, creating opportunities for
cross-service engagement. [Swiggy --- Our
Businesses](https://www.swiggy.com/corporate/our-business/)

### 10.6 Negative Growth Loops

#### Poor Delivery Experience

``` text
Late / Incorrect Order
        ↓
Lower Satisfaction
        ↓
Lower Trust
        ↓
Lower Repeat Probability
        ↓
Lower Frequency
```

#### Discount Dependency

``` text
Heavy Discount
      ↓
Higher Orders
      ↓
Discount Removed
      ↓
Lower Perceived Value
      ↓
Orders Decline
```

This is why:

> **Promotional growth should not be confused with sustainable
> retention.**

------------------------------------------------------------------------

## 11. Key Growth Insight

The strongest long-term opportunity is not:

> **"How do we get users to order once?"**

It is:

> **"How do we make the second and third order easier and more reliable
> than the first?"**

That shifts the product focus from acquisition-only growth toward:

**Trust → Habit → Frequency → Retention**

This is the behavioral loop Smart Reorder is designed to strengthen.

------------------------------------------------------------------------

## 12. Business Context

Swiggy's own FY2024--25 reporting describes its platform as an
integrated model spanning Food Delivery, Quick Commerce and adjacent
offerings, with a focus on consumer convenience and platform-wide
engagement. FY2024--25 highlights reported 17.7 million average monthly
transacting users across B2C, 923.31 million B2C orders, and 4.43
platform frequency. [Swiggy FY2024--25 Annual
Report](https://www.swiggy.com/corporate/wp-content/uploads/2025/07/Swiggy-AR-FY25_Interative_Spread-View_29.07.25.pdf)

Swiggy's Food Delivery segment reported 14.7 million average monthly
transacting users in FY2024--25, with 238,083 average monthly
transacting restaurant partners. [Swiggy FY2024--25 Investor
Presentation](https://www.swiggy.com/corporate/wp-content/uploads/2025/08/Corporate-Deck-FY24-25.pdf)

More recent FY2025--26 results reported Food Delivery GOV growth of
22.6% year over year and platform monthly transacting users of 25.2
million, reinforcing the importance of both frequency and platform-level
engagement. [Swiggy FY2025--26
Results](https://www.swiggy.com/corporate/press-release/swiggys-food-delivery-gov-grew-22-6-yoy-with-inr-1-000-cr-in-adjusted-ebitda-overall-revenue-surges-45-to-inr-6383-cr-losses-narrow-by-inr-281-cr-yoy/)

### Why repeat ordering matters

A repeat-order product can contribute to:

-   Higher order frequency
-   Lower decision effort
-   Stronger user retention
-   Better utilization of existing marketplace supply
-   More predictable demand
-   Potentially stronger unit economics than purely promotion-driven
    ordering

The strategic goal is therefore:

> **Increase frequency through product value, not simply through
> incentives.**

------------------------------------------------------------------------

## 13. Key Metrics

### North Star Candidate

## Monthly Orders per Active Food User

For this teardown, this is the key behavioral metric because the
proposed product is intended to increase **repeat ordering frequency**
among existing users.

It should not be treated as Swiggy's official North Star metric.

### Acquisition

-   New users
-   CAC
-   First-order conversion
-   Install → order conversion

### Activation

-   First-order completion
-   Time to first order
-   First-order success rate

### Engagement

-   Orders/user/month
-   Sessions/user
-   Search → order conversion
-   Reorder rate

### Retention

-   7/30/90-day retention
-   Repeat-order rate
-   Churn
-   Active months

### Marketplace

-   Orders/restaurant
-   Restaurant utilization
-   Delivery partner utilization
-   Delivery time
-   Cancellation rate

### Economics

-   GOV
-   Contribution margin
-   Delivery cost/order
-   Discount/order
-   Customer acquisition cost

------------------------------------------------------------------------

## 14. What We Should Optimize

Suppose the strategic goal is:

> **Increase food-order frequency without damaging unit economics.**

The key behavioral outcome becomes:

### **Incremental monthly orders per retained user**

Why?

Because simply increasing orders through heavy discounts can create
misleading growth.

We want:

**More orders**

-   

**Healthy retention**

-   

**Healthy contribution economics**

------------------------------------------------------------------------

## 15. Competitive Advantage

Swiggy's longer-term differentiation can come from more than food
delivery alone.

The platform has expanded from Food Delivery into Quick Commerce and
Dining Out, and its unified-app approach is intended to connect
consumers and partners across offerings. [Swiggy --- Our
Businesses](https://www.swiggy.com/corporate/our-business/)

### Traditional food-delivery proposition

> **"Get food delivered."**

### Broader ecosystem proposition

> **"Solve everyday convenience needs through one platform."**

This can create more frequent touchpoints and more opportunities for
users to remain active within the ecosystem.

However, this teardown deliberately focuses on **Food Delivery repeat
ordering**, rather than trying to solve the entire Swiggy ecosystem at
once.

------------------------------------------------------------------------

## 16. Product Opportunities

Based on the user journey and growth analysis, I identified three
potential product opportunities.

The solutions intentionally vary in scope, expected impact, and
implementation complexity.

### Option A --- Smart Reorder

#### Concept

Predict what a user is likely to reorder and surface it contextually.

Example:

> **Your usual Friday dinner?**

The system considers signals such as:

-   Previous orders
-   Day/time patterns
-   Restaurant preference
-   Item frequency
-   Current availability
-   Current price

### User value

The user can return to a known-good choice with minimal effort.

### Potential upside

-   High repeat-order relevance
-   Low decision effort
-   Potential increase in order frequency
-   Relatively focused MVP

### Key risk

A poor recommendation can feel intrusive or irrelevant.

------------------------------------------------------------------------

### Option B --- Personalized Food Home

#### Concept

Adapt the Food Home experience based on current user intent.

Possible modules:

-   Reorder
-   Favorites
-   Fast reliable options
-   Nearby discovery
-   New restaurants
-   Best-value options

### User value

Reduces decision fatigue without eliminating discovery.

### Potential upside

-   Broad reach
-   Personalized discovery
-   Can support both new and returning users

### Key risk

A highly personalized home could over-optimize for familiar choices and
reduce restaurant discovery.

------------------------------------------------------------------------

### Option C --- Restaurant Reliability Layer

#### Concept

Make delivery and order reliability more visible when users evaluate
restaurants.

Possible signals:

-   Historical delivery reliability
-   Order accuracy
-   Cancellation behavior
-   ETA consistency

### User value

Reduces uncertainty before ordering.

### Potential upside

-   Builds trust
-   Could improve decision quality
-   Creates incentives for operational consistency

### Key risk

Reliability scores are complex to calculate fairly and could create
unintended incentives or disadvantage smaller restaurants.

------------------------------------------------------------------------

## 17. Opportunity Comparison

  ----------------------------------------------------------------------------
  Dimension                Smart Reorder  Personalized Food  Reliability Layer
                                                       Home 
  ------------------- ------------------ ------------------ ------------------
  User value                    **High**               High               High

  Retention potential           **High**               High       Medium--High

  Implementation         **Low--Medium**             Medium               High
  complexity                                                

  Experimentability             **High**               High             Medium

  Risk                       Low--Medium             Medium               High

  Strategic upside                  High           **High**       Medium--High
  ----------------------------------------------------------------------------

### Initial assessment

**Smart Reorder** is the most focused intervention for the specific
repeat-order problem.

**Personalized Food Home** has broader strategic upside but affects a
much larger part of the experience.

**Reliability Layer** could improve trust but requires more complex
data, fairness, and partner considerations.

------------------------------------------------------------------------

## 18. RICE Prioritization

To prioritize the three opportunities, I use:

> **RICE = Reach × Impact × Confidence ÷ Effort**

Because Swiggy's internal user-level and engineering data is
unavailable, these scores are **assumption-based estimates for portfolio
prioritization**, not claims about Swiggy's internal prioritization.

### Scoring assumptions

-   **Reach:** Relative number of target users affected
-   **Impact:** Expected effect on repeat ordering / retention
-   **Confidence:** Confidence in the estimated impact
-   **Effort:** Relative product, data, and engineering complexity

  Opportunity                    Reach   Impact   Confidence   Effort       RICE
  ---------------------------- ------- -------- ------------ -------- ----------
  **Smart Reorder**                  8      2.5         0.90        3   **6.00**
  **Personalized Food Home**         8      2.5         0.80        5   **3.20**
  **Reliability Layer**              6      2.5         0.70        6   **1.75**

### Result

## 🥇 Priority 1 --- Smart Reorder

Smart Reorder receives the highest RICE score because it combines:

-   High relevance to the target problem
-   Broad reach among repeat users
-   High confidence
-   Relatively low implementation complexity
-   Clean experimentation

------------------------------------------------------------------------

## 19. Product Decision

### Build first: **Smart Reorder**

The MVP should focus on:

``` text
Past Behavior
    ↓
Predict Likely Reorder
    ↓
Check Availability + Price
    ↓
Surface Recommendation
    ↓
User Reviews / Modifies
    ↓
Explicit Confirmation
    ↓
Checkout
```

### Why this decision?

The goal is not to build the biggest personalization system first.

The goal is to:

> **Reduce uncertainty with the smallest meaningful product
> intervention.**

Smart Reorder lets us test whether **reducing decision effort actually
increases repeat ordering** before investing in a broader personalized
home experience.

------------------------------------------------------------------------

## 20. Final Recommendation

### Build: **Smart Reorder**

A contextual reorder module that predicts high-probability repeat
purchases and makes them easier to initiate.

### Example

Friday, 8 PM:

> **Your usual Friday dinner?**

**Biryani --- Favorite Restaurant**

`Order Again →`

The user can inspect and modify the order before confirming.

### Important product principle

Smart Reorder should **recommend**, not silently reorder.

The final transaction must remain under explicit user control.

------------------------------------------------------------------------

## 21. MVP Experience

### Step 1 --- Identify Repeat Behavior

Detect patterns such as:

-   Same restaurant repeatedly ordered
-   Same item repeatedly ordered
-   Consistent day/time behavior
-   Recent successful order history

------------------------------------------------------------------------

### Step 2 --- Generate Candidate Reorder

Example:

> **Your usual Friday dinner?**

The system should consider:

-   Previous behavior
-   Current availability
-   Current price
-   Restaurant operating status
-   User's recent activity

------------------------------------------------------------------------

### Step 3 --- Surface at the Right Moment

Possible surfaces:

-   Home
-   Post-order
-   Relevant meal-time context
-   Search / discovery surfaces

The first MVP should test a **single high-visibility surface** rather
than launching across the entire app.

------------------------------------------------------------------------

### Step 4 --- Allow Modification

The user should be able to:

-   Change quantity
-   Modify items
-   Add/remove items
-   Change address
-   Review price
-   Choose another restaurant

------------------------------------------------------------------------

### Step 5 --- Explicit Confirmation

The user confirms the order.

No automatic purchase.

------------------------------------------------------------------------

## 22. MVP Feature Scope

### Must Have

-   Repeat-order candidate detection
-   Personalized reorder recommendation
-   Availability validation
-   Current price validation
-   Order modification
-   Explicit confirmation
-   Basic recommendation feedback

### Should Have

-   Day/time context
-   Restaurant-level preferences
-   Item-level preferences
-   "Not interested" feedback
-   Recommendation explanations

### Future Scope

-   Context-aware meal planning
-   Household/shared ordering
-   More advanced preference modeling
-   Cross-service personalization
-   Conversational ordering

### Out of Scope

-   Automatic ordering without confirmation
-   Fully autonomous food purchasing
-   Replacing restaurant discovery
-   Optimizing purely for order count

------------------------------------------------------------------------

## 23. Product Principles

### 1. Predict, don't assume

A recommendation should be based on meaningful behavioral evidence.

### 2. Recommend, don't automatically order

The user remains in control.

### 3. Preserve discovery

Smart Reorder should complement, not replace, restaurant exploration.

### 4. Respect current reality

Availability, price, restaurant status, and delivery conditions must be
checked before surfacing a reorder.

### 5. Optimize for long-term value

The goal is not simply more transactions.

It is:

**More valuable repeat behavior + healthy retention + sustainable
economics.**

------------------------------------------------------------------------

## 24. Experiment Design

### Core hypothesis

> **Users who receive contextual Smart Reorder recommendations will
> place more repeat orders than comparable users using the existing
> Swiggy experience, without materially increasing cancellations or
> reducing discovery.**

------------------------------------------------------------------------

## 25. A/B Test

  Group           Experience
  --------------- --------------------------------------------
  **Control**     Existing Swiggy Food Delivery experience
  **Treatment**   Existing experience + Smart Reorder module

The experiment should target users with meaningful prior ordering
history because the product depends on repeat behavior.

### Potential eligibility criteria

-   Multiple completed Food Delivery orders
-   At least one repeated restaurant/item pattern
-   Sufficient recent ordering history

These criteria would be validated during experiment design rather than
treated as fixed requirements.

------------------------------------------------------------------------

## 26. Primary Success Metric

### **Repeat-Order Conversion Rate**

**Definition:**

> Percentage of eligible users exposed to a reorder opportunity who
> complete a repeat order within the defined attribution window.

### Why this metric?

The product hypothesis is specifically about reducing friction in repeat
ordering.

A simple CTR would only tell us:

> "Did people click?"

We need to know:

> **"Did the product actually create more repeat transactions?"**

------------------------------------------------------------------------

## 27. Secondary Metrics

### Engagement

-   Smart Reorder impressions
-   Reorder CTR
-   Time to checkout
-   Reorder completion rate
-   Orders/user/month

### Retention

-   30-day retention
-   Repeat-order frequency
-   Active months
-   Reorder share of total orders

### User experience

-   Recommendation acceptance
-   "Not interested" rate
-   Cancellation after reorder
-   Customer complaints
-   Satisfaction

------------------------------------------------------------------------

## 28. Guardrail Metrics

### Marketplace

-   Restaurant diversity
-   Orders/restaurant concentration
-   New-restaurant discovery
-   Delivery time
-   Cancellation rate

### Economics

-   Average order value
-   Discount/order
-   Contribution margin
-   Delivery cost/order

### User behavior

-   Overall ordering frequency
-   Broader Food Home engagement
-   Discovery engagement
-   User satisfaction

A successful experiment should increase repeat ordering **without
turning Swiggy into a closed loop where users only see familiar
restaurants**.

------------------------------------------------------------------------

## 29. Instrumentation

The experiment should measure the funnel end-to-end.

  Event                           Purpose
  ------------------------------- ------------------------------
  `reorder_candidate_generated`   Measure candidate generation
  `reorder_impression`            Measure exposure
  `reorder_clicked`               Measure interest
  `reorder_modified`              Measure customization
  `reorder_checkout_started`      Measure intent
  `reorder_completed`             Measure conversion
  `reorder_rejected`              Measure negative feedback
  `reorder_cancelled`             Measure post-order quality
  `reorder_feedback_submitted`    Measure user perception

### Funnel

``` text
Eligible User
      ↓
Candidate Generated
      ↓
Recommendation Seen
      ↓
Recommendation Clicked
      ↓
Checkout
      ↓
Order Completed
      ↓
Repeat Behavior
```

------------------------------------------------------------------------

## 30. Decision Framework

### Scale

If:

-   Repeat-order conversion improves
-   Order frequency improves
-   30-day retention improves or remains healthy
-   Cancellation and satisfaction guardrails remain healthy
-   Contribution economics remain acceptable

→ **Expand Smart Reorder**

### Iterate

If:

-   Recommendation engagement is strong
-   Users click but do not complete orders

→ Investigate:

-   Price changes
-   Availability
-   Checkout friction
-   Recommendation relevance

### Reconsider

If:

-   Users ignore recommendations
-   Repeat-order behavior does not improve
-   Discovery declines materially
-   Satisfaction deteriorates

→ **Revisit the underlying hypothesis before scaling.**

------------------------------------------------------------------------

## 31. Expected Learning

The first experiment should answer:

1.  **Do users want contextual reorder recommendations?**
2.  **Does reducing decision effort increase repeat ordering?**
3.  **How much personalization is useful before recommendations become
    intrusive?**
4.  **Does Smart Reorder increase frequency without reducing
    discovery?**
5.  **Can repeat-order growth happen without heavier discounting?**

These answers determine whether Swiggy should expand into a broader
**Personalized Food Home** experience.

------------------------------------------------------------------------

## 32. Final Product Thesis

> **Swiggy's opportunity is not simply to make food discovery easier. It
> is to recognize when a user no longer needs discovery and instead
> wants confidence and speed.**

The product strategy is therefore:

**Successful Order → Preference → Contextual Reorder → Lower Effort →
Higher Frequency → Retention**

Smart Reorder is deliberately a focused first step.

It tests the core behavioral hypothesis before Swiggy invests in a much
broader personalization layer.

------------------------------------------------------------------------

## Sources

-   [Swiggy --- Our
    Businesses](https://www.swiggy.com/corporate/our-business/)
-   [Swiggy --- About Us](https://www.swiggy.com/corporate/)
-   [Swiggy --- Delivering for Everyone / Swiggy
    One](https://www.swiggy.com/corporate/delivering-for-everyone/)
-   [Swiggy FY2024--25 Annual Report /
    Highlights](https://www.swiggy.com/corporate/wp-content/uploads/2025/07/Swiggy-AR-FY25_Interative_Spread-View_29.07.25.pdf)
-   [Swiggy FY2024--25 Investor
    Presentation](https://www.swiggy.com/corporate/wp-content/uploads/2025/08/Corporate-Deck-FY24-25.pdf)
-   [Swiggy FY2025--26
    Results](https://www.swiggy.com/corporate/press-release/swiggys-food-delivery-gov-grew-22-6-yoy-with-inr-1-000-cr-in-adjusted-ebitda-overall-revenue-surges-45-to-inr-6383-cr-losses-narrow-by-inr-281-cr-yoy/)

### Research note

This case study combines publicly available product/company information
with **PM assumptions and qualitative analysis**.

Any RICE scores, metric targets, user assumptions, and experiment
parameters are **proposed for this case study and are not presented as
proprietary Swiggy data**.
