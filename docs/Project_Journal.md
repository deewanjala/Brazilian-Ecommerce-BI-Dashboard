## Day 2
**Date:** July 13, 2026

Today I learned that successful Power BI dashboards depend heavily on proper data modelling.

Initially, my monthly revenue trend displayed only a single data point. After investigating the issue, I discovered that the relationship between the Calendar table and Orders table was based on a datetime field rather than a date field.

Creating an Order Date column and rebuilding the relationship resolved the issue.

Lessons learned:

- Always use a dedicated Calendar table.
- Relationships should use matching date formats.
- Investigate the data model before troubleshooting visuals.
- Sort Month-Year columns using a numeric YearMonth Sort column.


## Sprint Reflection 

Today's session marked a significant turning point in my learning journey. Rather than focusing solely on building dashboards in Power BI, I learned something far more valuable: analytical thinking before visualization.

## Key Lessons

### 1. Start with the Business Question

A good dashboard begins by understanding the business problem before creating visuals.

Questions I should always ask:
- What problem am I trying to solve?
- Will this visualization answer the business question?
- Can stakeholders easily understand the insight?

A dashboard is only successful if it enables better decision-making.



### 2. Correlation Does Not Imply Causation

An observed relationship between variables does not necessarily indicate a cause-and-effect relationship.

From now on, I should:
- Separate assumptions from evidence.
- Treat relationships as hypotheses until validated.
- Avoid unsupported conclusions.


### 3. Ask "Why?"

Rather than accepting results at face value, I should continually ask:

- Why is this happening?
- What evidence supports this observation?
- What other factors could explain this result?

This encourages objective, evidence-driven analysis.


### 4. Every Visual Must Answer Three Questions

Every dashboard visual should answer:

1. What does the visual show?
2. Why does it matter?
3. What action should decision-makers take?

Visualization should support decisions rather than simply display data.


### 5. The Three Levels of Analytics

#### Descriptive Analytics
**Question:** What happened?

Summarizes historical performance.


#### Diagnostic Analytics
**Question:** Why did it happen?

Explains the factors contributing to the outcome.



#### Prescriptive Analytics
**Question:** What should we do?

Recommends actions based on analytical insights.

This framework reminded me that analytics is about moving from observation to action.


### 6. Business Intelligence Cycle

Data
→ Information
→ Insights
→ Recommendations

Raw data only becomes valuable after it is transformed into actionable business knowledge.


### 7. Importance of Data Modeling

Before troubleshooting visuals, verify:
- Relationships
- Data types
- Date formats
- Keys
- Sorting fields

Many reporting issues originate from poor data modeling rather than visualization errors.

### 8. Document Everything

A professional analyst documents every important decision made during a project.

Documentation improves reproducibility, collaboration, and future maintenance.

Examples include:

- Data cleaning decisions
- DAX measures
- Business assumptions
- Dashboard insights
- Business recommendations

### 9. Let the Data Speak

Avoid forcing the data to support a preconceived opinion.

Instead:

Observe.

Investigate.

Validate.

Conclude.

The analyst's responsibility is to communicate evidence rather than assumptions.

## Personal Takeaway

Today's biggest mindset shift was realizing that Business Intelligence is not about creating beautiful dashboards.

It is about asking better questions, thinking critically, validating assumptions with evidence, and producing insights that support better business decisions.

From now on, I want every dashboard I build to tell a complete story:

**What happened?**

↓

**Why did it happen?**

↓

**What should the business do next?**

** A good Business Intelligence Analyst is not remembered because they knew the most DAX functions.**

They're remembered because people could trust them.

Trust that:

- they checked the data,
- they admitted when they didn't know,
- they documented their work,
- they didn't exaggerate conclusions,
- and they always sought the truth in the data.

My reputation as an analyst will not be built on how impressive my dashboards look, but on the integrity of the analysis behind them.

# In God we trust. Others must give data; we analyze it and bring evidence.
Curiosity asks the question. Data provides the clues. Analysis reveals the story. Integrity protects the truth.

## Day 3
**Date:** July 14, 2026

## Growth doesn't happen by accident. It comes through consistent learning, discipline, and putting knowledge into practice.

# Components 
1. Evidence

What does the chart show?

2. Insight

What does it mean?

3. Limitation

What doesn't this tell us?

4. Recommendation

What should we analyze next?

## Principle 1: Preserve the raw data.

Raw data should rarely be deleted.

Instead:

- Preserve the original dataset.
- Create analysis-ready subsets when necessary.
- Document every filtering or cleaning decision.
- Investigate anomalies separately before drawing conclusions.

This ensures transparency, reproducibility, and trust in the analytical process.

## Principle 2: A correct relationship is not always a sufficient relationship.

When a visual produces unexpected results:

1. Verify the business question.
2. Verify the data.
3. Verify the relationships.
4. Verify filter propagation.
5. Only then investigate DAX.

Many Power BI problems are caused by filter context rather than incorrect calculations.

## Sprint 2 — Lesson

Today I learned that relationships in a data model are only part of the story. Filter propagation determines whether one table can influence another during calculations.

I also learned that Business Intelligence does not end with building a visualization. Every analysis should answer four questions:

1. What does the visual show?
2. What does it mean?
3. What are its limitations?
4. What action should the business take?

The objective is not simply to present data but to support evidence-based decision-making.

