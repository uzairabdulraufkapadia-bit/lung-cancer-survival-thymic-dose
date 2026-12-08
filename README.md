# What Affects Survival After Lung Cancer Radiotherapy?

**A personal practice project, built out of curiosity**

Muhammad Uzair Abdul Rauf Kapadia · BE Biomedical Engineering, Salim Habib University, Karachi · December 2026

---

## Where this started

When I was seventeen, my uncle was treated with radiotherapy for lung cancer. My family believed the treatment would cure him. Instead, he became weaker after every round.

I kept asking myself one question.

> **If a treatment is meant to cure cancer, why does the patient get weaker?**

My biomedical engineering degree gave me part of the answer. Radiation kills cancer cells, but it also reaches the healthy organs around the tumour.

Recently I learned about one of those organs, the **thymus**. It is a small organ in the chest where the body's T cells, the immune cells that fight cancer, mature. It often receives radiation during lung cancer treatment, and recent research has linked a higher dose to the thymus with a higher chance of the cancer spreading.

That made my old question sharper. **Could radiation be weakening the body's own defence while it fights the tumour?**

I wanted to understand how researchers answer a question like this. I learned that it needs two things I had never used before.

1. **Survival analysis**, to study how long patients live and what changes that.
2. **Causal inference**, to tell whether something truly *causes* harm or just comes *together* with harm.

So I built this project to teach myself both.

---

## What I did, in two parts

| | Part 1 | Part 2 |
|---|---|---|
| **Data** | Real records of 422 lung cancer patients treated with radiotherapy | 3,000 simulated (pretend) patients |
| **My question** | What affects survival after radiotherapy? | If thymic dose really harms patients, which analysis finds the truth? |
| **What I learned** | Survival curves, Cox models, and how hidden factors can fool a result | Confounding, comorbidity, immunotherapy, and mediation |

---

## Part 1 · Real patients

**The data.** I used public clinical data from the NSCLC-Radiomics (Lung1) collection on The Cancer Imaging Archive. For each patient it records age, sex, cancer stage, cancer type, how long the patient was followed, and whether the patient died. It does **not** include radiation dose.

**First, the overall picture.**

![Overall survival](images/overall_survival.png)

- 373 of the 422 patients died during follow-up. 49 were still alive when follow-up ended. I kept them in, because they still tell us they lived *at least* that long. This is called **censoring**.
- Half of the patients had died by **18 months**. This is the **median survival**.

**Then, does cancer stage matter?** I expected early-stage (Stage I) patients to live much longer.

![Survival by stage](images/survival_by_stage.png)

They did not. All four stage curves overlapped, and the log-rank test confirmed there was no clear difference (p = 0.77).

**So I became a detective.** I checked the patients' ages.

| Stage | Average age |
|---|---|
| I | 74.1 |
| II | 72.9 |
| IIIa | 66.6 |
| IIIb | 65.8 |

Stage I patients were about **8 years older**. Early-stage lung cancer is usually treated with surgery. Patients who get radiotherapy *instead* are often older or less fit. So in this group, "early stage" may also mean "weaker patient". This is my hypothesis, not something this data can prove.

**Then I used a Cox model**, which looks at age, stage, cancer type and sex all together. When I added age, the stage results moved, but they still stayed close to "no effect".

| Stage (compared with Stage I) | Stage only | With age added |
|---|---|---|
| II | 0.88 | 0.93 |
| IIIa | 0.94 | 1.07 |
| IIIb | 0.81 | 0.92 |

**What Part 1 taught me.** Age explained part of the puzzle, but not all of it. The rest is probably things like heart or lung disease, which this data does not record. **You can only adjust for what you have measured.** This is called **unmeasured confounding**, and it is the same problem anyone studying thymic dose must solve.

---

## Part 2 · Pretend patients

> ⚠️ **All data in Part 2 is simulated.** The rules below are my own choices for testing methods. The results are **not** findings about the real thymus.

**Why pretend patients?** No public dataset includes thymic dose. So I made 3,000 pretend patients and wrote the rules myself. Because I wrote the rules, I knew the true answer. Then I checked whether each method could find it, like a teacher who knows the answers before marking a test.

**The rules I wrote**

- Tumours in the middle of the chest get more radiation on the thymus (about 20 Gy vs 8 Gy), **and** they are more dangerous on their own.
- More thymic dose means more danger.
- Thymic dose damages thymic health, and a damaged thymus means more danger.
- Heart or lung disease makes thymic dose more harmful.
- Immunotherapy helps more when the thymus is healthy.

![Simulation results](images/simulation_results.png)

**What happened**

| Question | True answer | What I found |
|---|---|---|
| Dose effect, ignoring tumour position | about 1.80 | **2.50**, fooled |
| Dose effect, accounting for tumour position | about 1.80 | **1.81**, correct |
| Extra harm in patients with heart or lung disease | 1.35 | **1.35**, correct |
| Does a healthy thymus help immunotherapy? | Yes | **Yes** (0.55, below 1 means less danger) |
| Share of harm passing through the thymus | about 34% | **29%**, close but not exact |

**What Part 2 taught me**

- **The lazy model was fooled.** It blamed the dose for danger that really came from where the tumour was. When I accounted for tumour position, the answer was almost exactly right.
- **Some patients may be more vulnerable.** The model found the extra harm I built in for patients with heart or lung disease.
- **Immunotherapy and the thymus.** The benefit depended on thymic health. The number was not exact, because I measured thymic health *before* radiation while my rule used it *after* radiation. When you measure something matters.
- **My simple method was not good enough for mediation.** It found 29% instead of 34%. Proper causal mediation methods are needed, and I have not learned them yet.

---

## The answer to my question, so far

Part 1 showed me that real hospital data can hide the truth when important factors are not recorded. Part 2 showed me that when those factors *are* recorded, the right methods can find the truth. But simple methods still have limits.

So my question from age seventeen is not answered yet. To know whether radiation to the thymus truly harms patients, you need **detailed real patient records** and **stronger causal methods**. That is what I want to learn next.

---

## Limitations

- Part 1 data has no radiation dose, so it says nothing about the thymus.
- 56 of 422 patients were left out of the Cox model because of missing age or cancer type.
- Part 2 uses simulated data with rules I chose. It tests methods, not biology.
- My mediation method is basic and gave an approximate answer.
- I did not check the proportional hazards assumption of the Cox models.

---

## How to run it

1. Open `lung_survival_practice.ipynb` in Google Colab.
2. Click **Runtime → Run all**. The first cell installs `lifelines` and downloads the Lung1 clinical data directly from The Cancer Imaging Archive.
3. Part 2 needs no download. It uses a fixed random seed (42), so you get the same results every time.

**Tools.** Python, pandas, NumPy, lifelines, matplotlib, Google Colab

---

## Data and citations

The Lung1 clinical data comes from The Cancer Imaging Archive (TCIA), NSCLC-Radiomics collection, and is used under TCIA's data usage policy for non-commercial use.

- Aerts, H. J. W. L. et al. Decoding tumour phenotype by noninvasive imaging using a quantitative radiomics approach. *Nature Communications* 5, 4006 (2014). https://doi.org/10.1038/ncomms5006
- Data from NSCLC-Radiomics. The Cancer Imaging Archive. https://doi.org/10.7937/K9/TCIA.2015.PF0M9REI
- Clark, K. et al. The Cancer Imaging Archive (TCIA): maintaining and operating a public information repository. *Journal of Digital Imaging* 26, 1045–1057 (2013).
