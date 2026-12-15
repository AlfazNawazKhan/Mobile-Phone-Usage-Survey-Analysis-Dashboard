# Mobile Phone Usage Survey: Analysis Dashboard

An Excel-based analysis of a 100-respondent survey on how mobile phones are used for education, and how that use relates to study performance, distraction and health. Raw responses are summarised with PivotTables, three charts and two slicers on a dashboard sheet.

**Author:** Md. Alfaz Nawaz Khan Shrabon
**File:** `Project_3.xlsx`
**Tools:** Microsoft Excel (Tables, PivotTables, PivotCharts, Slicers, dashboard layout)

---

## 1. Project Overview

The survey asks respondents how they use their phones for study, which features and apps help most, what distracts them, and what health effects they notice. The project cleans the responses into an Excel Table, summarises them with PivotTables, and presents the main results on a single dashboard with Age and Gender slicers.

| Item | Detail |
|---|---|
| Respondents | 100 (IDs 1–100) |
| Questions (columns) | 21 |
| Age groups | 16–20 (15), 21–25 (72), 26–30 (8), 31–35 (5) |
| Gender | Male 81, Female 19 |
| Operating system | Android 81, iOS 19 |
| Phone ownership | 100% own a mobile phone (the column has no variation) |

> Survey period, location, institution and sampling method are not recorded in the workbook.

---

## 2. Workbook Structure

| Sheet | Visibility | Purpose | Status |
|---|---|---|---|
| `Sheet1` | Visible | Raw survey responses (Excel Table `Table2`, A1:U101) | Done, needs cleaning |
| `Sheet2` | Visible | **Dashboard:** title, 6 pivots, 3 charts, 2 slicers | Partly done |
| `Pivot1` | Hidden | Education use × Gender (% of total) | Done, not on dashboard |
| `Pivot2` | Hidden | Health rating × Gender (% of total) | Done, not on dashboard |
| `List` | Hidden | Helper pivots for Daily usage and Health Risks (no value fields) | Unfinished leftover |

### Survey columns (`Sheet1`)

| Group | Columns |
|---|---|
| Profile | ID, Names, Age, Gender, Mobile Phone, Mobile Operating System |
| Educational use | Mobile phone use for education, Mobile phone activities, Helpful for studying, Educational Apps, Useful features, Beneficial subject |
| Study impact | Daily usages, Performance impact, Usage distraction, Attention span |
| Health | Health Risks, Usage symptoms, Symptom frequency, Health precautions, Health rating |

---

## 3. Completed Work

- [x] **Data collection and structuring:** 100 responses across 21 questions, stored as an Excel Table (`Table2`).
- [x] **Dashboard sheet (`Sheet2`)** titled "Mobile uses survey data analysis dashboard", with rounded-rectangle panels.
- [x] **Chart 1, pie:** "Students Ratio Using Mobile phone Features" (share of each phone activity).
- [x] **Chart 2, bar:** "How Students using mobile phones for education?" (Frequently / Sometimes / Rarely / Never).
- [x] **Chart 3, bar:** "Which Perpose is the smartphones are mostly used?" (Research / Browsing Material / Accounting).
- [x] **Supporting pivots on the dashboard:**
  - Performance impact (count by rating)
  - Daily usage hours × Gender (% of row)
  - Respondents by Gender
- [x] **Slicers:** `Age` and `Gender`. Age is connected to 8 pivots, Gender to the 4 dashboard pivots that do not already use Gender as a field.
- [x] **Percent-of-total calculations** in the pivots (activities, education use × gender, health rating × gender).
- [x] **Hidden analysis pivots** (`Pivot1`, `Pivot2`) kept for reference.

---

## 4. Key Findings (n = 100)

**Educational use**
- 78% use their phone for education *Sometimes* (53) or *Frequently* (25); 10 say *Never* and 10 *Rarely*.
- 94% say the phone is helpful for studying.
- Educational videos are the most-used app type (54), and internet access is the most useful feature (70).
- *Research* is the subject that benefits most (48 of 99 answers), ahead of *Browsing Material* (33) and *Accounting* (18).

**Usage and distraction**
- 65% spend more than 4 hours a day on their phone (4–6 hours: 40; over 6 hours: 25).
- 52% agree or strongly agree on the performance-impact question; 17% disagree or strongly disagree; 29 are neutral.
- *While Studying* (34) is the most common distraction point, followed by class lectures (23) and exams (20). 21 say the phone is not distracting.
- 70 say their attention span is affected.

**Health**
- 57 say there are health risks, 21 say only partially, and 20 say no.
- Sleep disturbance (26 alone), headache (23 alone) and "All of these" (32) are the most reported symptoms; 52 report symptoms *Sometimes* and 9 *Frequently*.
- *Limiting Screen Time* is the most common precaution (35); 22 take none.
- Most respondents rate their health Good (42) or Excellent (34).

> The sample is 81% male and 72% aged 21–25, so gender and age comparisons rest on small groups (19 female, 5 aged 31–35) and should be read with caution.

---

## 5. Incomplete Parts and Known Issues

### Data quality (needs fixing)

| # | Issue | Where | Suggested fix |
|---|---|---|---|
| 1 | Respondent **ID 49** answered only 5 of 19 questions (14 blank) | `Sheet1` | Remove it, or mark it as incomplete and exclude it from the analysis |
| 2 | 8 more respondents (IDs 4, 62, 64, 69, 73, 79, 83, 89) each have 1–2 blank answers, which show up as `(blank)` in the pivots | `Sheet1` | Fill in, or label as "No response" |
| 3 | **Multiple answers in one cell**, separated by `;` | `Mobile phone activities`, `Usage symptoms`, `Health rating` | Split into one Yes/No column per option so each option is counted correctly |
| 4 | `Health rating` is a single rating, but some cells hold several (e.g. `Excellent;Good;Fair;Poor`, `Good;Fair`) | `Sheet1` | Re-check these responses and keep one rating |
| 5 | "All of these" overlaps with the specific options (e.g. `Social Media;All of these`) | Activities, Symptoms | Replace with the actual list of options, or drop the overlap |
| 6 | Typos in the data: `Reasarch`, `IOS` | `Sheet1` | Correct to `Research` and `iOS` |
| 7 | Column headers with a trailing space (`Gender `, `Mobile Phone `) | `Sheet1` | Trim them |
| 8 | `Mobile Phone` is "Yes" for all 100 rows, so it carries no information | `Sheet1` | Remove, or mention that it was a screening question |
| 9 | The `Names` column holds personal identifiers | `Sheet1` | Remove or anonymise before sharing or publishing the project |

### Dashboard and presentation issues

| # | Issue | Suggested fix |
|---|---|---|
| 10 | Chart 1 title says "Features", but it shows *activities* | Retitle: "Mobile Phone Activities" |
| 11 | Chart 3 title says "Perpose" (typo) and "purpose", but it shows the *beneficial subject* | Retitle: "Subjects Where the Phone Helps Most" |
| 12 | Chart 2 title is ungrammatical | Retitle: "How Often Students Use Phones for Education" |
| 13 | The pie chart carries the merged categories from issue 3 (e.g. `Social Media;Messaging`) | Fix the data first, then refresh |
| 14 | Sheet names are generic (`Sheet1`, `Sheet2`) | Rename to `Data` and `Dashboard` |
| 15 | The `List` sheet holds pivots with no value fields, and `Pivot1` / `Pivot2` sit hidden and unused | Finish them, move them onto the dashboard, or delete them |

### Not yet done

- [ ] **No health section on the dashboard:** health risks, symptoms, symptom frequency, precautions and health rating are not charted. Only the hidden `Pivot2` touches health.
- [ ] **No KPI cards:** total respondents, % who find the phone helpful, % using it more than 4 hours a day.
- [ ] **No age or operating-system view:** both are only available through slicers.
- [ ] **Limited cross-analysis:** for example daily usage × performance impact, or usage hours × symptoms.
- [ ] **No written insights on the dashboard:** the findings above exist only in this README.
- [ ] **Missing survey documentation:** survey date, location, population, sampling method, and the exact question wording behind each column (the meaning of "Attention span: Yes" and "Performance impact: Agree" is not recorded).
- [ ] **No statistical testing:** only counts and percentages, with no significance checks and no mention of the sample imbalance on the dashboard itself.
- [ ] **No exported deliverable:** no PDF or screenshot of the dashboard.

---

## 6. How to Use

1. Open `Project_3.xlsx` in Microsoft Excel (slicers and PivotTables need the desktop version).
2. Go to `Sheet2` (the dashboard) and use the **Age** and **Gender** slicers to filter the charts and pivots.
3. After editing `Sheet1`, use **Data → Refresh All** so pivots and charts update.
4. To view the hidden sheets, right-click any sheet tab and choose **Unhide**.

---

## 7. Suggested Next Steps (priority order)

1. Fix the data: handle ID 49 and the blanks, split the multi-answer cells, correct typos, and remove or anonymise `Names`.
2. Refresh all pivots and correct the three chart titles.
3. Rename the sheets and delete or finish the `List` sheet.
4. Add KPI cards and a health section (risks, symptoms, precautions) to the dashboard.
5. Add an "Insights" box and a note about the sample size and gender imbalance.
6. Document the survey source and questions, then export the dashboard as PDF.

---

## 8. Skills Demonstrated

Survey data organisation · Excel Tables · PivotTables with percent-of-total and percent-of-row calculations · PivotCharts · slicers · dashboard layout · categorical data analysis
