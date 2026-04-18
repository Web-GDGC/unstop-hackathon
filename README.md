# Abroad Study Success Predictor

A standalone, browser-based ML-style prediction tool that estimates your chances of success in higher studies abroad based on your academic profile and background.

---

## How to Run

No installation required. Just open `abroad_study_predictor.html` in any modern browser (Chrome, Firefox, Edge, Safari).

```
double-click → abroad_study_predictor.html
```

---

## What It Does

The tool collects 11 input parameters from the user, runs them through a **weighted scoring model**, and outputs:

- A **score out of 100**
- A **verdict** (High / Good / Moderate / Challenging)
- A **per-factor breakdown** showing where you're strong or weak
- **Personalised recommendations** to improve your profile

---

## Input Parameters

| Parameter | Type | Range / Options |
|---|---|---|
| 10th grade % | Slider | 40 – 100 |
| 12th grade % | Slider | 40 – 100 |
| Average CGPA | Slider | 4.0 – 10.0 |
| GRE / GMAT score | Slider | 0 (N/A) – 340 |
| IELTS / TOEFL band | Slider | 0 (N/A) – 9.0 |
| Research / Publications | Dropdown | None / 1–2 / 3+ |
| Work / Internship experience | Dropdown | None / Internships / Full-time |
| Extracurriculars / Leadership | Dropdown | Minimal / Some / Leadership |
| SOP quality | Dropdown | Weak / Average / Strong |
| Recommendation letters | Dropdown | Generic / Good / Strong |
| Target country tier | Dropdown | Competitive / Moderate / Accessible |

---

## How the Model Works

### Step 1 — Factor Scoring

Each parameter is converted into a **factor score (0–100)** using the following logic:

#### 1. Academic Record (Weight: 30%)

The three academic inputs are combined using a sub-weighted formula:

```
academic_raw = (tenth% × 0.20) + (twelfth% × 0.35) + (cgpa/10 × 100 × 0.45)
academic_score = academic_raw / 100 × 100
```

- 10th grade is weighted least (20%) — it matters but is furthest from university admissions
- 12th grade carries more weight (35%) — directly relevant for undergrad/postgrad
- CGPA carries the most weight (45%) — the primary metric universities look at

#### 2. GRE / GMAT (Weight: 15%)

Mapped to a score based on competitive thresholds:

```
GRE = 0 (not taken)  →  score = 45
GRE ≥ 320            →  score = 95  (excellent)
GRE ≥ 310            →  score = 80  (good)
GRE ≥ 300            →  score = 65  (average)
GRE < 300            →  score = 50  (below average)
```

#### 3. English Proficiency / IELTS (Weight: 15%)

```
IELTS = 0 (not taken)  →  score = 40
IELTS ≥ 7.5            →  score = 95  (excellent)
IELTS ≥ 7.0            →  score = 80  (good)
IELTS ≥ 6.5            →  score = 65  (meets minimum)
IELTS < 6.5            →  score = 50  (below most cutoffs)
```

#### 4. Research / Publications (Weight: 15%)

```
None           →  score = 40
1–2 papers     →  score = 72
3+ papers      →  score = 95
```

#### 5. Work / Internship Experience (Weight: 10%)

```
None              →  score = 40
1–2 internships   →  score = 68
Full-time work    →  score = 90
```

#### 6. SOP Quality (Weight: 7%)

```
Weak / generic   →  score = 35
Average          →  score = 65
Strong & unique  →  score = 92
```

#### 7. Letters of Recommendation (Weight: 7%)

```
Generic / weak   →  score = 35
Good LORs        →  score = 65
Strong LORs      →  score = 92
```

#### 8. Extracurriculars / Leadership (Weight: 5%)

```
Minimal         →  score = 35
Some activity   →  score = 65
Leadership/awards → score = 88
```

---

### Step 2 — Weighted Total Score

All factor scores are combined using their weights:

```
total = Σ (factor_score × weight)
      = (academic × 0.30)
      + (gre      × 0.15)
      + (language × 0.15)
      + (research × 0.15)
      + (work     × 0.10)
      + (sop      × 0.07)
      + (lor      × 0.07)
      + (extra    × 0.05)
```

Total weight adds up to **1.00 (100%)**.

---

### Step 3 — Country Tier Bonus

A small bonus is added based on the target country's accessibility:

```
Competitive (USA/UK/Canada)  →  +0 bonus
Moderate (EU/AUS/NZ)         →  +5 bonus
Accessible (Asia/others)     →  +10 bonus
```

This reflects the fact that less competitive destinations have lower average cutoffs.

---

### Step 4 — Final Score & Verdict

```
final_score = min(100, round(total + country_bonus))
```

| Score Range | Verdict | Meaning |
|---|---|---|
| 80 – 100 | High chance of success | Strong profile, competitive for top universities |
| 65 – 79 | Good — likely to succeed | Solid profile, a few areas to polish |
| 50 – 64 | Moderate — needs improvement | Workable, but gaps need addressing |
| Below 50 | Challenging — significant gaps | Major strengthening required before applying |

---

## Weight Rationale

| Factor | Weight | Why |
|---|---|---|
| Academic record | 30% | Core eligibility — most universities have CGPA cutoffs |
| GRE / GMAT | 15% | Required for most grad programs especially in USA/Canada |
| English proficiency | 15% | Mandatory for non-native English speakers |
| Research | 15% | Highly valued for MS/PhD programs |
| Work experience | 10% | Critical for MBA; useful for MS |
| SOP | 7% | Can make or break borderline applications |
| LOR | 7% | Strong LORs differentiate similar academic profiles |
| Extracurriculars | 5% | Tie-breaker, adds personality to the application |

---

## UI & Frontend

The entire app is a **single HTML file** with no external dependencies (except Google Fonts for typography).

### Structure

```
abroad_study_predictor.html
├── <style>          → All CSS (dark theme, layout, animations)
├── <body>           → HTML structure
│   ├── header       → Title and description
│   ├── .card × 3   → Academic / Tests / Profile input sections
│   ├── .predict-btn → Triggers the predict() function
│   └── #result      → Hidden until prediction runs
│       ├── gauge SVG     → Animated circular score display
│       ├── factors-grid  → Per-factor bar chart
│       └── tips-list     → Personalised recommendations
└── <script>         → predict() function — all model logic
```

### Key JavaScript Function

```javascript
function predict() {
  // 1. Read all slider and dropdown values
  // 2. Compute per-factor scores using thresholds
  // 3. Apply weighted sum formula
  // 4. Add country bonus and clamp to 100
  // 5. Update the SVG gauge, verdict, bar chart, and tips
}
```

### Animated Gauge (SVG)

The circular gauge uses an SVG `<circle>` with `stroke-dasharray` and `stroke-dashoffset` to animate the arc:

```
circumference = 2 × π × 46 ≈ 289
offset = circumference - (score / 100) × circumference
```

A CSS transition on `stroke-dashoffset` creates the smooth fill animation when results appear.

---

## Limitations

- This is a **heuristic model**, not a trained machine learning model on real admission data.
- Weights are based on general patterns in international university admissions — actual requirements vary by university, country, and program.
- Does not account for financial profile, visa history, or specific program prerequisites.
- SOP and LOR quality are self-reported — use honest self-assessment for accurate results.

---

## Possible Enhancements

- Add **field of study** as a parameter (STEM vs Humanities vs Business)
- Add **country-specific** scoring profiles (e.g. Germany requires different thresholds than USA)
- Train weights on **real admission outcome datasets** (e.g. GradCafe data)
- Add a **university shortlist recommender** based on the score
- Export results as a **PDF report**

---

## Tech Stack

| Technology | Usage |
|---|---|
| HTML5 | Structure |
| CSS3 | Styling, dark theme, animations |
| Vanilla JavaScript | Model logic, DOM updates |
| SVG | Animated score gauge |
| Google Fonts | DM Serif Display + DM Sans typography |

---

*Built as a guidance tool. Always verify requirements directly with your target universities.*
