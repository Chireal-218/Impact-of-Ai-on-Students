# The Impact of Generative AI on Student Academic Performance and Mental Health

## An Empirical Analysis of 50,000 Students

---

### Abstract

This study examines how generative AI tools affect university students' academic performance, skill development, and mental health using a comprehensive dataset of 50,000 students. Key findings include: **87.5% of students improved their GPA** post-semester (mean increase +0.203); GenAI usage exhibits a pronounced **inverted U-shaped relationship** with GPA improvement, peaking at 5-15 hours per week; high AI dependency (score ≥ 7) is associated with sharply rising anxiety and declining skill retention; **STEM students show the highest AI usage (10.49 h/week) and the highest burnout risk (30.0%)**; strict bans fail to reduce actual usage but elevate exam anxiety by 18.7% compared to permissive policies. We propose a four-dimensional strategic framework for higher education institutions navigating the AI paradigm.

---

## 1. Introduction

### 1.1 Background

Since late 2022, generative AI has triggered an unprecedented paradigm shift in higher education. Tools such as ChatGPT, Claude, and Gemini are now deeply embedded in students' daily workflows — from essay drafting and code debugging to reading comprehension and creative ideation. Yet the debate persists: are these tools "learning accelerators" or "cognitive crutches"? University administrators require systematic empirical evidence to answer three critical questions: Does GenAI usage genuinely improve academic outcomes? What secondary effects does it have on skill internalization and mental health? Can different policy frameworks effectively guide usage behavior?

### 1.2 Data and Methodology

This report is based on the Kaggle dataset *"Impact of AI on Students — Academic & Mental Health Dataset"* (N = 50,000). The dataset spans 15 original fields across four dimensions: academic metrics (pre- and post-semester GPA), AI usage behavior (weekly hours, primary use case, tool diversity, prompt engineering skill), mental health (exam anxiety level, burnout risk), and institutional context (AI policy, paid subscription status).

The analytical approach applies a difference-in-differences logic through the GPA change metric, combined with group aggregation, correlation matrices, and trend extrapolation across four levels: macro landscape, group heterogeneity, non-linear relationships, and interaction effects.

---

## 2. Macro Landscape: Overall Patterns of AI Usage and Academic Performance

### 2.1 Core Metrics Overview

| Metric | Mean | Std Dev | Notes |
|--------|------|---------|-------|
| Pre-Semester GPA | 3.146 | 0.479 | 4.0 scale |
| Post-Semester GPA | 3.349 | 0.496 | After semester |
| GPA Change | **+0.203** | 0.187 | 87.5% of students improved |
| GenAI Weekly Hours | 8.43 h | 8.27 | Extremely high dispersion (CV ≈ 0.98) |
| Traditional Study Hours | 11.21 h | 5.16 | |
| Total Study Hours | 19.64 h | | AI accounts for ~38% |
| Exam Anxiety | 4.27 /10 | 2.14 | Moderate to low |
| Skill Retention Score | 75.80 | 13.28 | 100-point scale |
| AI Dependency (self-rated) | 3.51 /10 | | Overall moderate |
| Tool Diversity | 2.80 | | Range 1-5 tools |

![GPA and GenAI Distributions](charts/01_gpa_genai_distributions.png)

At the aggregate level, post-semester GPA improved by **+0.203** compared to pre-semester, with **87.5%** of students experiencing positive growth and only 12.4% declining. This initially suggests that GenAI tools exert a positive net effect on academic outcomes.

However, the standard deviation of weekly GenAI hours (8.27, CV = 0.98) reveals extreme dispersion — ranging from near-zero (0.20 h/week) to heavy dependence (31.41 h/week). Such heterogeneity means aggregate averages mask critical subgroup differences that can only be revealed through stratified analysis. A weak negative correlation between AI and traditional study hours (r = -0.157) further suggests partial substitution rather than pure addition: GenAI use partly displaces traditional learning time.

---

## 3. Group Heterogeneity: Divergence by Major and Year

### 3.1 Major-Level Systematic Differences

![GPA by Major](charts/02_gpa_by_major.png)

| Major | Students | GenAI h/wk | GPA Change | Anxiety | Skill | High Burnout | Paid % |
|-------|----------|------------|------------|---------|-------|-------------|--------|
| STEM | 15,059 | **10.49** | **+0.217** | **4.43** | **76.80** | **30.0%** | 45.7% |
| Business | 12,538 | 8.28 | +0.194 | 4.25 | 75.26 | 24.3% | 41.7% |
| Medical | 6,476 | 7.55 | +0.201 | 4.23 | 75.49 | 23.2% | 40.4% |
| Arts | 5,933 | 7.27 | +0.197 | 4.17 | 75.66 | 22.7% | 41.0% |
| Humanities | 9,994 | **6.77** | +0.198 | **4.14** | 75.25 | **20.7%** | 39.9% |

STEM students lead across all AI usage indicators — weekly hours (10.49) exceed the mean by 24.4%, and paid subscriptions (45.7%) are 5.8 percentage points higher than the lowest (Humanities). This is explainable by task fit: programming and debugging are high-efficiency use cases for GenAI tools, giving STEM students stronger intrinsic motivation for frequent usage.

Yet STEM simultaneously exhibits the worst mental health profile — highest exam anxiety (4.43) and the highest proportion of high burnout risk (30.0%), nearly 10 percentage points above Humanities students. This creates a noteworthy paradox: the most AI-intensive cohort is also the most psychologically burdened. Is high AI usage triggered as an "anxiety compensation mechanism," or does heavy AI use intensify academic competition and push anxiety upward? The positive correlation between GenAI hours and anxiety (r = 0.269) supports the latter interpretation.

Encouragingly, STEM also leads in skill retention (76.80) and GPA change (+0.217), suggesting that when usage is oriented toward exploratory tasks like debugging, AI assistance can reinforce rather than undermine knowledge construction.

### 3.2 GPA Change Trajectory by Year of Study

![GPA by Year](charts/03_gpa_by_year.png)

| Year | Students | GPA Change | GenAI h/wk | Anxiety |
|------|----------|------------|------------|---------|
| Freshman | 11,031 | +0.132 | 8.45 | 4.28 |
| Sophomore | 9,860 | +0.177 | 8.45 | 4.30 |
| Junior | 11,045 | +0.226 | 8.38 | 4.26 |
| Senior | 10,634 | +0.243 | 8.46 | 4.27 |
| Graduate | 7,430 | **+0.252** | 8.41 | **4.23** |

GPA improvement follows a strictly monotonic upward trend from +0.132 (Freshman) to +0.252 (Graduate), nearly doubling. Notably, GenAI usage hours are nearly identical across years (8.38-8.46), meaning GPA divergence is driven not by usage quantity but by student maturity, self-regulated learning ability, and AI integration efficiency. Graduate students also report the lowest anxiety (4.23), suggesting that greater academic maturity enables more effective use of AI as a cognitive tool rather than a dependency object.

---

## 4. Non-Linear Effects: The Quality Leap from Quantity

### 4.1 The Inverted U-Shaped Curve

![Inverted U Curve](charts/04_inverted_u_curve.png)

| Weekly GenAI Hours | Avg GPA Change |
|--------------------|---------------|
| 0-5 h | +0.195 |
| 5-10 h | **+0.227** |
| 10-15 h | **+0.227** |
| 15-20 h | +0.197 |
| 20-25 h | +0.175 |
| 25-30 h | +0.158 |
| 30-35 h | +0.137 |

This is one of the report's most critical findings: **GenAI usage and GPA improvement exhibit a significant inverted U-shaped relationship**. The peak occurs in the 5-15 h/week range (+0.227), with a steady decline thereafter. At the extreme 30+ h/week range, the benefit drops to +0.137 — barely above the lowest-use bracket, representing near-zero marginal returns.

High-usage students (>20 h/week) constitute 10.0% (5,006) of the sample. While a minority, their combined metrics — 5.62 anxiety, 70.25 skill retention — signal a group that has already developed problematic dependency and requires targeted intervention.

### 4.2 Quality Stratification by Use Case

![Use Case Comparison](charts/05_use_case_comparison.png)

| Use Case | GPA Change | GenAI h/wk | Anxiety | Skill |
|----------|------------|------------|---------|------|
| Debugging/Troubleshooting | **+0.249** | 9.40 | 4.33 | **78.07** |
| Copywriting/Drafting | +0.200 | 7.63 | 4.20 | 75.23 |
| Ideation | +0.200 | 8.40 | 4.27 | 75.52 |
| Summarizing/Reading | +0.197 | 8.17 | 4.27 | 75.23 |
| Direct Answer Generation | **+0.133** | 8.46 | **4.29** | **73.72** |

The quality gap between use cases is striking. Debugging/Troubleshooting leads comprehensively (+0.249 GPA change, 78.07 skill retention) because it embeds AI in an inherently active cognitive process: students must first understand the problem, analyze logic, and form hypotheses before leveraging AI for verification or acceleration. AI serves as a "cognitive catalyst" rather than a "thought substitute."

Direct Answer Generation shows the lowest GPA change (+0.133) and skill retention (73.72). When AI is used to bypass cognitive processes entirely, the knowledge internalization pathway is severed and deep skill construction is undermined.

### 4.3 Prompt Engineering Skill as a Leverage Factor

![Prompt Skill](charts/08_prompt_skill.png)

| Prompt Skill Level | Post GPA | GPA Change | Skill Retention |
|--------------------|----------|------------|-----------------|
| Beginner | 3.334 | +0.185 | 71.10 |
| Intermediate | 3.334 | +0.187 | 75.83 |
| Advanced | **3.389** | **+0.248** | **82.05** |

Advanced students lead by +0.063 in GPA change and +10.95 in skill retention over Beginners. Since GenAI hours differ minimally across levels, this divergence is driven by **usage quality and efficiency rather than quantity**. Prompt engineering skill acts as a "leverage factor": identical usage time can yield substantially greater learning returns with higher-quality interaction strategies.

---

## 5. Mental Health and Burnout: The Double-Edged Sword

### 5.1 Three-Tier Burnout Differentiation

![Burnout Analysis](charts/06_burnout_analysis.png)

| Burnout Risk | % of Students | GenAI h/wk | Anxiety | GPA Change | Skill |
|-------------|--------------|------------|---------|------------|------|
| Low | 32.7% | 4.64 | 3.93 | +0.200 | 76.40 |
| Medium | 42.3% | 7.35 | 4.17 | +0.210 | 76.24 |
| High | 25.0% | **15.22** | **4.89** | +0.196 | 74.25 |

High-burnout students use GenAI for 15.22 h/week — 3.28 times that of the low-burnout group (4.64 h). This dramatic gap suggests two non-mutually-exclusive mechanisms: first, students in high-burnout states lean on AI as a "cognitive outsourcing" outlet to reduce subjective effort; second, prolonged AI interaction may drive cumulative cognitive fatigue, forming a "use → dependence → burnout → more use" vicious cycle.

High-burnout students' skill retention (74.25) is significantly lower than the low-burnout group (76.40), while GPA change is nearly identical (+0.196 vs +0.200). This indicates a **decoupling between short-term academic output and long-term capability accumulation** — students may maintain surface grades, but genuine deep learning and skill internalization have already been compromised.

### 5.2 The Mirror Effect of AI Dependency

![Dependency Trends](charts/10_dependency_trends.png)

![Mirror Effect](charts/12_mirror_effect.png)

Across the 1-10 self-rated dependency scale, anxiety and skill retention form a near-perfect mirror symmetry: as dependency rises, anxiety linearly climbs from 3.42 to 6.92 (a 102% increase), while skill retention falls from 76.00 to 63.55 (a 16.4% decline). GPA change also shifts direction progressively — stable at +0.205-0.210 up to dependency level 6, then accelerating downward to +0.108 at level 10.

This finding carries important early-warning value: perceived AI dependency can serve as a **leading indicator** of both psychological state and learning quality. The 6-7 range appears to be a critical threshold — beyond which multiple metrics deteriorate simultaneously.

---

## 6. Policy Impact Assessment

### 6.1 Comparison of Three Policy Regimes

![Policy Impact](charts/07_policy_impact.png)

| Policy | Students | GPA Change | GenAI h/wk | Anxiety | Skill |
|--------|----------|------------|------------|---------|------|
| Actively Encouraged | 14,988 | +0.206 | 8.48 | **4.12** | **76.13** |
| Allowed With Citation | 25,224 | **+0.208** | 8.42 | 4.12 | 75.91 |
| Strict Ban | 9,788 | +0.187 | 8.37 | **4.89** | 74.99 |

The most striking finding is that **GenAI usage hours are virtually identical across the three policy regimes** (8.37-8.48 h), meaning the ban failed to suppress actual usage behavior. This "ban-ineffectiveness" phenomenon warrants deep reflection: in a digital environment where AI tools have fully penetrated campus life, prohibitive policies cannot change behavior — they can only change the "legitimacy perception" of that behavior.

Strict_Ban policy students exhibit exam anxiety of 4.89, 0.77 points (18.7%) higher than the other two regimes. A plausible explanation: unable to prevent actual use, the ban creates additional psychological burden — students experience guilt and anxiety from the "rule-violation" feeling, and this cognitive dissonance amplifies during high-stakes exam periods.

From a comprehensive effectiveness perspective, **Allowed_With_Citation achieves the optimal balance** — highest GPA change (+0.208), lowest anxiety (4.12), and solid skill retention (75.91). This validates a fundamental management insight: **in the face of irreversible technological trends, "guidance and normalization" outperforms "prohibition and suppression."**

---

## 7. Correlation Network and Influence Hierarchy

![Correlation Heatmap](charts/09_correlation_heatmap.png)

| Relationship | Correlation | Interpretation |
|-------------|-------------|----------------|
| Pre GPA ↔ Post GPA | **0.927** | Strongest predictor: historical GPA dominates future GPA |
| GenAI Hours ↔ AI Dependency | **0.665** | Strong coupling between behavior and psychological dependency |
| Traditional Study ↔ GPA Change | **0.376** | Traditional study is the most actionable lever for GPA improvement |
| Anxiety ↔ AI Dependency | 0.308 | Perceived dependency significantly linked to anxiety |
| GenAI Hours ↔ Anxiety | 0.269 | Higher usage associated with higher anxiety |
| Skill Retention ↔ Tool Diversity | 0.197 | Marginal positive contribution from tool variety |
| Traditional Study ↔ GenAI Hours | **-0.157** | Substitution effect rather than complementarity |

The correlation network reveals a clear hierarchy: **Historical GPA → Traditional Study → AI Dependency → GenAI Usage**, with influence attenuating at each link but each carrying statistically significant weight. The 0.927 Pre-Post GPA correlation shows strong path dependency — any intervention's marginal effect must be evaluated against this inertial baseline. The far stronger correlation of traditional study with GPA change (r = 0.376) compared to GenAI hours (near zero, masked by the inverted U-shape in linear models) indicates that **traditional learning investment remains the primary driver of GPA improvement**.

---

## 8. Burnout Composition and Paid vs Free Comparison

![Burnout & Paid](charts/11_burnout_paid.png)

Burnout risk composition varies meaningfully across majors. STEM's 30.0% high-burnout proportion far exceeds Humanities' 20.7%. When comparing paid versus free subscription users, paid users show higher GenAI hours (10.33 vs 7.03), slightly higher post-GPA (3.352 vs 3.347), and marginally better GPA change (+0.207 vs +0.200).

---

## 9. Strategic Recommendations

### 9.1 Usage Guidance: Establish an "Optimal Range" Reference Standard

Data clearly identifies 5-15 h/week as the optimal GenAI usage range. We recommend:
- Introduce the "AI Usage Efficiency Curve" in freshman orientation to establish quantitative expectations around moderate usage
- Develop learning dashboards providing visual feedback on weekly AI usage with trend alerts
- Set 25 h/week as a red-alert threshold, triggering personalized intervention for students persistently exceeding it

### 9.2 Capability Building: Integrate Prompt Engineering into General Academic Competencies

Advanced users show a +0.063 GPA advantage and +11 point skill retention edge over Beginners. We recommend:
- Embed prompt engineering modules in general education curricula, teaching structured questioning, iterative refinement, and verification strategies
- Steer students from "direct answer retrieval" toward "exploratory problem-solving" usage modes
- Design a prompt skill certification framework, incorporating AI literacy into graduation requirements

### 9.3 Policy Design: Adopt "Citation Norms" as the Default Framework

Strict_Ban shows the worst GPA performance and highest anxiety, without reducing actual usage. We recommend:
- Establish Allowed_With_Citation as the recommended policy baseline
- Create AI usage transparency norms (tool, version, purpose, and modification extent) to move usage from the shadows into the open
- Clearly define the boundary between "legitimate use" and "prohibited substitution" within academic integrity frameworks, eliminating the anxiety generated by ambiguity

### 9.4 Mental Health: Establish Joint AI-Mental Health Monitoring

High-burnout students (25% of the sample) use AI 3.28x more than their low-burnout peers, and the linear relationship between perceived dependency and anxiety provides an actionable early-warning indicator. We recommend:
- Integrate AI dependency self-assessment into semester mental health screening, setting scores of 6-7 as the warning zone
- Provide targeted psychological counseling for students meeting both high AI usage (>15 h/week) and high dependency (≥7) criteria
- Incorporate "AI Usage and Psychological Boundaries" content into campus mental health campaigns

---

## 10. Conclusion

This analysis of 50,000 students reveals the complex role of generative AI in higher education. GenAI tools have a broadly positive net effect — 87.5% of students improved their GPA — but this is far from a uniform phenomenon. Academic benefits concentrate in the intersection of **moderate usage + exploratory use cases + high prompt engineering skill**, not in the simple linear function of usage hours. The inverted U-shaped curve, the quality stratification across use cases, and the systematic premium of prompt skills all converge on a core judgment: **quality of use matters far more than quantity**.

On the mental health dimension, high usage, high dependency, and high burnout risk form a tightly coupled risk chain. The mirror effect of perceived AI dependency — anxiety rising linearly as skill retention falls — provides an operationalizable tool for early identification and intervention.

Policy impact is equally instructive. Bans fail to prevent usage but succeed at creating anxiety; the gap between encouragement and open permission is marginal; the intermediate path of "Allowed With Citation" achieves the best equilibrium across GPA improvement, anxiety level, and skill retention — it achieves maximum behavioral normalization with minimum institutional friction.

> **GenAI in higher education is fundamentally a quality amplifier: skilled users harness its cognitive-augmentation benefits; dependent users suffer its thought-substitution harms. The central task of institutional design is not deciding whether students should encounter AI — that window has closed — but ensuring every student becomes a skilled user.**
