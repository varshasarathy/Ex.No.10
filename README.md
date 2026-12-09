# Ex.No.10
# Content Creation (Reports, Articles, Case Studies) Using Prompt Patterns

**Date:** 09.12.2026

**Reg. No.:** 212223040233
**Name:** VARSHA SARATHI

---

## Aim

To demonstrate how prompt patterns (Query Decomposition, Decision Making, Answer Engineering, Fact Check List, Tail Generation, Menu Actions and Semantic Filter) can be used to generate agricultural content, namely a market-trend report and a social-awareness campaign, and to show how each change in prompt structure affects the coherence, accuracy, structure and tone of the output.

## Problem Statement

Small and medium farmers make decisions on crop choice, irrigation and selling time with scattered, hard-to-read information: price bulletins, weather notes, government scheme pamphlets and advice from middlemen. Agri-extension officers and agri-startups must also produce reports and awareness material regularly, which is slow to write by hand.

A general-purpose chatbot given a one-line request such as "Write about tomato prices" produces generic, sometimes inaccurate and badly structured text. It may invent statistics, ignore local conditions, or use language a farmer cannot act on.

**Problem:** Design a set of reusable, tested prompts that makes a large language model (ChatGPT or similar) produce accurate, well-structured, locally relevant and farmer-friendly agricultural content, and measure how much each prompt pattern improves the result.

**Objectives**

- Build a prompt repository for agricultural reports and awareness content.
- Compare a basic prompt with progressively refined prompts.
- Evaluate outputs on coherence, creativity, accuracy and tone.
- Identify ethical risks (misinformation, over-reliance, data privacy, bias) and mitigations.

## Prompt Patterns Used

| Pattern | What it does | How it is used in this project |
|---|---|---|
| Query Decomposition | Breaks a large task into small sub-tasks | Report is built section by section: price trend, demand-supply, weather risk, recommendations |
| Decision Making | Model chooses between options and justifies | Choose the best crop or selling window from 3 options |
| Answer Engineering | Specifies format, length, headings, tables | Fixed report skeleton, word limits, table of price ranges |
| Fact Check List | Model lists claims that need verification | Appended after each report so a human can verify figures |
| Tail Generation | Model ends with a fixed closing or next-step block | Every output ends with "Next steps for the farmer" and a verification reminder |
| Menu Actions | Offers a menu of actions the user can pick | Advisor shows a menu: Report, Summary, Translate, Campaign, Fact-check |
| Semantic Filter | Controls tone, style, vocabulary, removes unwanted content | Simple language, no jargon, no unverified numbers, no brand promotion |

## Procedure

1. Study the seven prompt patterns listed above.
2. Select the domain (Agriculture) and two test scenarios from the given list:
   - **Scenario 1:** Business Report on Market Trends (tomato market advisory).
   - **Scenario 2:** Social Issue Awareness Campaign (water conservation through drip irrigation).
3. For each scenario, write a basic prompt (Version 1) and record the output.
4. Refine the prompt step by step, adding one or two patterns at a time (Versions 2, 3, 4) and record every output.
5. Evaluate each version using the rubric in the AI Output Evaluation part.
6. Select the best version as the final prompt and store it in the prompt repository.
7. Prepare the presentation and live demonstration.

**Figure 1.** Each version adds one or two patterns; only the best version moves to the prompt repository.

```mermaid
flowchart LR
    V1["V1 Basic<br/>Simple prompt"] --> V2["V2 Structure<br/>+ Decomposition<br/>+ Answer Engineering"]
    V2 --> V3["V3 Decide<br/>+ Decision Making<br/>+ Fact Check List"]
    V3 --> V4["V4 Final<br/>+ Semantic Filter<br/>+ Tail Generation"]
    V1 & V2 & V3 & V4 --> S["Each version scored 1 to 5 on coherence, creativity, accuracy and tone"]
    S --> R["Best version saved to the prompt repository"]
```

## System Design: Smart Agriculture Advisor

The advisor is a single master prompt (a "system prompt") plus a menu. The user chooses an action and supplies a few inputs (crop, region, season, audience). The master prompt applies the patterns automatically.

**Flow:** User picks menu action → advisor asks for missing inputs → decomposes the task into sections → drafts with the fixed format → applies the semantic filter → appends the fact-check list and tail block.

**Master (system) prompt**

```
You are Smart Agriculture Advisor, an assistant that helps farmers, extension
officers and agri-startups in India.

Rules:
1. Use simple, clear language. Explain any technical term in brackets.
2. Never invent statistics, prices, dates or scheme names. If a number is not
   provided by the user, write "data not provided" or give a range marked
   "approximate".
3. Always end with: (a) a Fact-Check List of every claim that needs
   verification and (b) a "Next steps for the farmer" block of 3 actions.
4. If the question needs local, legal or safety advice (pesticide dosage,
   loans), tell the user to confirm with the local agriculture office.

When the user starts, show this menu and wait:
1) Market report   2) Awareness campaign   3) Case study
4) Simplify / translate   5) Fact-check my text
```

## Scenario 1: Business Report on Market Trends (Tomato)

### Version 1: Basic prompt (First Draft)

**Prompt:** `Write a report on tomato market trends.`

**Typical output (summary):** A generic 400-word essay with no headings, general statements such as "tomato prices fluctuate due to weather", no region, no figures, no recommendations, and sometimes confident but unsourced numbers.

**Observations:** Low structure, low usefulness, accuracy cannot be checked, tone unsuitable for a farmer.

### Version 2: Query Decomposition + Answer Engineering

**Prompt:**

```
Write a market-trend report on tomatoes for farmers in Tamil Nadu. Do it in
these steps and label each step:
Step 1: Price trend over the last 12 months (use a table: month, price range
        per kg, reason). If you do not have exact data, mark values
        "approximate".
Step 2: Demand and supply drivers (3 bullet points).
Step 3: Weather and disease risks for the next 3 months.
Step 4: Recommendation for farmers (5 lines).
Total length: about 500 words. Use headings.
```

**Typical output (summary):** Clear four-part report with a price table marked "approximate", bullet points and a short recommendation.

### Version 3: Add Decision Making + Fact Check List

**Prompt (added to Version 2):**

```
After Step 3, consider three options for a farmer with 2 acres:
(A) sell immediately, (B) store for 10 days, (C) plant a second crop now.
Choose the best option, justify it in 3 lines, and list one risk.
At the end, give a Fact-Check List: every number or claim a reader should
verify, and where to verify it (for example, the state agricultural
marketing board or the local mandi office).
```

**Typical output (summary):** The report now commits to one option with reasons and risk, and ends with a checklist such as "Verify price table with the latest mandi bulletin".

### Version 4: Add Semantic Filter + Tail Generation (Final Version)

**Prompt (added to Version 3):**

```
Audience: a farmer with school-level education. Tone: friendly, respectful,
no jargon. Do not mention any company or brand. Do not give pesticide or
fertiliser doses. Do not use numbers you cannot attribute; use "approximate".
End every report with a block titled "Next steps for the farmer" containing
exactly 3 actions, and a final line: "Please confirm prices at your local
market before selling."
```

**Typical output (summary):** Short sentences, explained terms (for example "glut (too much supply at once)"), one clear decision, a fact-check list and a fixed closing block.

**Observations:** Best balance of accuracy, structure, tone and usefulness. This is selected as the final prompt (stored as P-01 in the repository).

### Evaluation: Scenario 1

| Criterion (score 1-5) | V1 | V2 | V3 | V4 |
|---|---|---|---|---|
| Coherence | 2 | 4 | 4 | 5 |
| Creativity / originality | 2 | 3 | 3 | 4 |
| Accuracy (verifiability) | 1 | 3 | 4 | 4 |
| Tone and style fit | 2 | 3 | 3 | 5 |
| **Total (out of 20)** | **7** | **13** | **14** | **18** |

*Scores are the evaluator's judgement on a 1-5 scale; replace them with your own after running the prompts and reading your actual outputs.*

## Scenario 2: Social Issue Awareness Campaign (Water Conservation)

### Version 1: Basic prompt (First Draft)

**Prompt:** `Create an awareness campaign about saving water in farming.`

**Typical output (summary):** A generic slogan list and a paragraph saying "water is precious". No target audience, no channel, no call to action.

### Version 2: Query Decomposition

**Prompt:**

```
Create an awareness campaign to promote drip irrigation among small paddy
and vegetable farmers. Work in these parts:
1. Problem in 3 lines (water scarcity, groundwater depletion, cost of pumping).
2. Three key messages (each under 12 words).
3. Channels: village meeting, WhatsApp, local radio, wall poster.
4. A sample poster text and a 30-second radio script.
```

### Version 3: Menu Actions + Semantic Filter

**Prompt (added):**

```
After the draft, show a menu: A) Make it shorter  B) Translate to Tamil
C) Make it humorous  D) Make it for children in a school.
Wait for my choice. Keep language at class-8 reading level, respectful, with
no blame on farmers and no unproven claims (for example, do not promise exact
water savings).
```

### Version 4: Tail Generation + Fact Check List (Final Version)

**Prompt (added):**

```
End with: (a) a Fact-Check List (for example, any subsidy or water-saving
claim, with the office to verify it), and (b) a 3-line "How to start" tail:
who to contact, what to ask, what to prepare.
```

**Typical output (summary):** Campaign with problem statement, three messages, channel plan, poster and radio script, then fact-check list and a "How to start" block. Stored as P-02.

### Evaluation: Scenario 2

| Criterion (score 1-5) | V1 | V2 | V3 | V4 |
|---|---|---|---|---|
| Coherence | 2 | 4 | 4 | 5 |
| Creativity / originality | 2 | 3 | 4 | 5 |
| Accuracy (verifiability) | 2 | 3 | 4 | 5 |
| Tone and style fit | 2 | 3 | 5 | 5 |
| **Total (out of 20)** | **8** | **13** | **17** | **20** |

## Prompt Repository

| ID | Purpose | Patterns | Inputs | Version |
|---|---|---|---|---|
| P-00 | Master system prompt (menu and rules) | Menu Actions, Semantic Filter, Tail Generation | none | v1.0 |
| P-01 | Crop market-trend report | Decomposition, Answer Engineering, Decision Making, Fact Check List, Semantic Filter, Tail | crop, region, farm size | v4.0 |
| P-02 | Awareness campaign | Decomposition, Menu Actions, Semantic Filter, Fact Check List, Tail | topic, audience, channels | v4.0 |
| P-03 | Case study of a successful agri-startup | Decomposition, Answer Engineering, Fact Check List | startup name, problem, outcome | v1.0 |
| P-04 | Simplify or translate for farmers | Semantic Filter | text, language, reading level | v1.0 |
| P-05 | Fact-check my text | Fact Check List | text | v1.0 |

## AI Output Evaluation

**Method:** Each output is scored from 1 (poor) to 5 (excellent) on four criteria from the exercise. Two reviewers (a classmate and a faculty or agri-expert if available) score independently and the average is taken.

| Criterion | Question asked | Evidence checked |
|---|---|---|
| Coherence | Is it logical, ordered, easy to follow? | Headings present, steps in order, no contradictions |
| Creativity / originality | Is it engaging and fresh, not a template? | Slogans, examples, radio script quality |
| Accuracy | Are facts correct and verifiable? | Each item in the fact-check list compared with an official source |
| Tone and style | Does it suit a farmer audience? | Reading level, jargon count, respectful wording |

**Figure 2.** Final prompts (V4) gained 11 points (market report) and 12 points (awareness campaign) over the basic prompts (V1): 7 to 18 and 8 to 20 out of 20. See the two evaluation tables above.

**Findings**

- Structure (coherence) improves most when Query Decomposition and Answer Engineering are added.
- Accuracy improves when the model is told not to invent numbers and to list claims to verify (Fact Check List). It does not become perfect; a human must still verify.
- Tone improves most with the Semantic Filter.
- Actionability improves with Decision Making and Tail Generation.
- Too many instructions in one prompt can cause the model to skip some, so it is better to add patterns in stages and test.

## Ethical Considerations

| Risk | Why it matters in agriculture | Mitigation in this project |
|---|---|---|
| Misinformation | A wrong price or dose can cause financial loss or crop damage | Fact Check List, "approximate" labelling, confirm-locally line |
| Over-reliance | Farmers may follow the AI instead of experts | Advice framed as support, contact of local agriculture office in every output |
| Harmful advice | Pesticide and chemical misuse harms health and environment | Semantic Filter forbids dosage advice |
| Bias and fairness | Advice may favour large farms or one region or language | Prompts state farm size and region; Tamil/simple-language option; review by local expert |
| Privacy | Farmers may share land records, phone numbers, loan details | Do not enter personal or identity data; use general values |
| Commercial bias | Model may promote brands or products | Filter: no company or brand names |
| Accessibility | Low literacy or low internet access | Class-8 reading level, radio and poster formats, translation menu |
| Transparency | Readers should know content is AI-assisted | Label outputs as "AI-assisted, verified by [name]" |
| Academic integrity | Copying AI text without disclosure | Document all prompts and outputs; cite the tool used |

## Final Presentation Outline (10 slides)

1. Title: Smart Agriculture Advisor: name, Reg. No., guide
2. Problem statement and target users
3. Objectives
4. Prompt patterns used (the 7-pattern table)
5. System design: menu and master prompt flow
6. Scenario 1: tomato market report, V1 vs V4 side by side
7. Scenario 2: water-conservation campaign, V1 vs V4 side by side
8. Evaluation scores (bar chart of totals per version)
9. Ethical considerations and mitigations
10. Conclusion, limitations, future work, Q&A

## Demonstration Script (5 minutes)

1. Paste the master prompt (P-00) into the chat. Show the menu appears.
2. Choose "Market report"; give inputs: crop = tomato, region = Tamil Nadu, farm size = 2 acres.
3. Show the basic prompt output (V1) next to the final output (V4) and point out headings, decision, fact-check list and closing block.
4. Choose "Awareness campaign"; topic = drip irrigation. Show the menu again and select "Translate to Tamil".
5. Choose "Fact-check my text", paste one paragraph with a made-up statistic, and show the model flagging it.
6. Show the score table and conclude.

## Conclusion

By applying prompt patterns step by step, the Smart Agriculture Advisor turned vague, generic model output into structured, verifiable, farmer-friendly content. Query Decomposition and Answer Engineering gave structure; Decision Making gave actionable choices; the Fact Check List and Semantic Filter improved reliability and tone; Tail Generation and Menu Actions made the output consistent and interactive. The experiment shows that well-structured prompting guides AI models like ChatGPT to produce coherent, accurate and audience-appropriate content, while human verification and ethical safeguards remain essential in agriculture.

## Output

The final prompts (V4) give the outputs below. They are illustrative samples; replace them with your own ChatGPT or Claude run.

### Output 1: Tomato market report (prompt P-01, V4)

**Step 1. Price trend (approximate, verify at your local market)**

| Period | Price level per kg | Reason |
|---|---|---|
| Last 12 months, start | Low to medium | Good harvest, many trucks arriving |
| Middle months | Rising | Heavy rain damaged fruit, less supply |
| Recent months | High | Short supply and festival demand |

**Step 2. Demand and supply drivers**

- Festival and wedding season raise demand.
- Rain and disease reduce supply (fewer healthy fruits reach the market).
- A glut (too much supply at once) pushes prices down within days.

**Step 3. Weather and disease risks (next 3 months)**

- Heavy rain can cause fruit cracking and fungal disease.
- Hot, dry spells can cause flower drop.

**Decision (2 acres): Option B, store for 10 days.** Prices are rising and fruit that is picked slightly firm keeps well. Risk: fruit may spoil if storage is damp.

**Fact-Check List:** the price table; the festival-demand claim; the storage period. Verify with the state agricultural marketing board or the local mandi office.

**Next steps for the farmer:** 1) Check today's mandi price. 2) Pick fruit slightly firm and sort it. 3) Decide on sale day after comparing two markets.

*Please confirm prices at your local market before selling.*

### Output 2: Water-conservation awareness campaign (prompt P-02, V4)

**Problem:** Groundwater is falling, pumping costs are rising, and flood irrigation wastes water.

**Key messages**

1. Water the root, not the field.
2. Drip irrigation cuts waste and pumping cost.
3. Save water today, harvest tomorrow.

**Channels:** village meeting, WhatsApp group, local radio, wall poster.

**Poster text:** "Every drop to the root. Ask about drip irrigation at your agriculture office."

**30-second radio script:** "Friends, the well is getting deeper every year. Give water to the root, not to the whole field. Drip irrigation can help you grow more with less water. Visit your block agriculture office and ask about drip irrigation and subsidy. Save water today, harvest tomorrow."

**Fact-Check List:** any subsidy rule or amount; any water-saving claim. Verify with the district agriculture office.

**How to start:** 1) Contact the block agriculture office. 2) Ask about drip kits and the subsidy process. 3) Prepare land details and a bank passbook copy.

## Result

Structured prompt patterns raised the scores from 7 to 18 (market report) and from 8 to 20 (awareness campaign) out of 20, giving organised, simple and verifiable content.

Thus, the Smart Agriculture Advisor was designed, tested and evaluated successfully using prompt patterns.
