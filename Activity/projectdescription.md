# Job Market Text Analysis: A Five-Year NLP Activity

## Project Description

This educational project introduces Natural Language Processing (NLP) and exploratory text analysis through the investigation of 100 synthetic job advertisements spanning 2022–2026. Acting as labor-market analysts, students develop Python-based workflows to preprocess unstructured job descriptions, identify frequently occurring terms, extract technical and soft skills, and visualize how skill requirements and work arrangements evolve over time. The activity combines starter code, independent programming tasks, data visualization, and evidence-based interpretation to build practical text analytics skills.

**Level:** Beginner–intermediate  
**Estimated duration:** 3 hours  
**Language:** Python  
**Total score:** 100 points (+10 bonus)

## Learning Objectives

By completing this activity, students should be able to:

- Clean, normalize, tokenize, and remove stopwords from text.
- Analyze word frequencies and n-grams across different years.
- Transform unstructured text into numerical features using Bag of Words and TF-IDF.
- Extract skills using dictionary-based phrase matching.
- Quantify and visualize annual skill prevalence and percentage-point changes.
- Compare job descriptions using cosine similarity.
- Interpret analytical results and communicate limitations.
- Optionally, apply K-means clustering and PCA to explore job categories.

## Project Files

```text
job-market-text-analysis/
├── README.md
├── job_listing_text_analysis_activity.ipynb
└── job_listings_2022_2026.csv
```

The instructor's separate `job_listing_text_analysis_master.ipynb` contains reference solutions and should be retained by the instructor until the activity is completed.

## Dataset

The dataset contains 100 fictional job listings, with 20 postings per year from 2022 through 2026. It covers Technology, Finance, Retail, and Services. Each row represents one job advertisement.

| Column | Description |
|---|---|
| `job_id` | Unique posting identifier |
| `year` | Posting year |
| `posting_date` | Date of advertisement |
| `job_title` | Advertised position |
| `industry` | Industry category |
| `company` | Fictional employer |
| `experience_level` | Required experience category |
| `work_mode` | On-site, hybrid, or remote |
| `description` | Unstructured job description used for NLP |

## Research Questions

1. How do frequently used words and phrases change between 2022 and 2026?
2. Which skills are emerging, declining, or stable over the five-year period?
3. How do skill requirements differ across industries?
4. How do work arrangements evolve over time?
5. How similar are job descriptions within and across years?
6. Can unsupervised learning identify meaningful groups of job descriptions (optional)?

## Getting Started

Use Python 3 with Jupyter Notebook, JupyterLab, VS Code, or Google Colab. Install dependencies in a terminal:

```bash
python -m pip install pandas numpy matplotlib scikit-learn notebook
```

Place the activity notebook and CSV in the same working directory, then launch:

```bash
jupyter notebook job_listing_text_analysis_activity.ipynb
```

For Google Colab, upload the activity notebook and the CSV into the session working directory. If dependencies are missing, uncomment the `%pip install` line in the first notebook cell.

## Student Tasks and Grading

| Activity | Expected output | Points |
|---|---|---:|
| Data audit | Missing-value and duplicate checks; annual posting counts | 10 |
| Text preprocessing | Cleaning function, token counts, before/after comparison, length boxplot | 10 |
| N-gram analysis | Top 10 unigrams and bigrams for 2022 and 2026 | 15 |
| TF-IDF | Shared vocabulary and trajectories of at least five terms | 15 |
| Skill trajectories | At least six skill trajectories, ranked changes, industry heatmap and industry comparison | 20 |
| Work arrangement and similarity | Stacked bar chart, 100 × 100 similarity heatmap and mean similarity comparisons | 15 |
| Final report | 200–300-word evidence-based interpretation | 15 |
| **Total** | | **100** |
| Optional clustering | K-means, PCA scatter plot, centroid terms and annual cluster composition | **+10** |

## Methodological Guidelines

Fit a single TF-IDF vocabulary across all five years to enable consistent comparisons. For skill extraction, match phrases in the original descriptions using case-insensitive word boundaries and count each skill at most once per posting.

Annual skill prevalence is calculated as:

```text
Prevalence (%) = 100 × postings mentioning a skill / total postings in that year
Change (percentage points) = prevalence in 2026 − prevalence in 2022
```

Use within-industry denominators for industry-specific comparisons. Exclude self-pairs when computing within-year mean cosine similarity. Distinguish term frequency, TF-IDF importance, and skill prevalence when interpreting findings.

## Submission Requirements

- Complete every required `TODO` without deleting starter code.
- Replace `NotImplementedError` placeholders with working implementations.
- Execute the notebook from top to bottom and retain the outputs.
- Include at least eight labeled visualizations, including skill trajectories and heatmaps.
- Answer all interpretation prompts in Markdown.
- Include a 200–300-word final report with three quantified findings, comparisons across years and industries, two limitations, and a recommendation for collecting real job advertisements.
- Submit the completed `.ipynb` notebook.

## Limitations and Responsible Interpretation

All job listings are synthetic and contain deliberately simulated temporal patterns. The balanced sample supports classroom comparisons but does not measure actual job-market volume or establish real labor-market trends. A skill mention is not proof of required proficiency, and dictionary-based matching can miss synonyms or context. TF-IDF and clustering results are exploratory rather than causal evidence.

This project is intended for educational use.
