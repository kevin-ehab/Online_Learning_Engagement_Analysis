# Online Learning Engagement Analysis

An exploratory data analysis project investigating learner engagement, course completion, participation, and academic performance in an online learning dataset.

## Project Overview

This project analyzes learner behavior and performance to answer questions such as:

- What is the overall probability of completing a course?
- How does completion vary across learning modes and courses?
- How does learner engagement differ between learning modes?
- What is the relationship between study time and final scores?
- Which learner groups may need additional support?

The analysis is implemented in Python using pandas, NumPy, Matplotlib, Seaborn, and SciPy.

## Dataset

The dataset contains **5,010 learner records** and **18 columns** describing demographic information, learning behavior, assessment scores, engagement, completion, and performance.

### Main Features

| Feature | Description |
|---|---|
| `learner_id` | Unique learner identifier |
| `gender` | Learner gender |
| `age` | Learner age |
| `education_level` | Learner education level |
| `course_type` | Type of course taken |
| `learning_mode` | Learning method used |
| `region` | Learner region |
| `device_type` | Device used for learning |
| `study_hours_per_week` | Weekly study time |
| `videos_watched` | Number of videos watched |
| `forum_posts` | Number of forum posts |
| `assignments_completed_score` | Assignment performance score |
| `quiz_score` | Quiz score |
| `engagement_score` | Overall engagement score |
| `final_score` | Final performance score |
| `participation_level` | Low, Medium, or High participation |
| `completion_status` | Whether the learner completed the course |
| `performance_category` | Learner performance category |

## Data Cleaning

The original dataset contained:

- **10 duplicated rows**
- **27 missing values**
- A `videos_watched` column containing values such as `"26 videos"`
- A categorical `completion_status` column

The following preprocessing was performed:

1. Removed the `" videos"` text from `videos_watched` and converted it to an integer.
2. Converted `completion_status` to binary values:
   - `1` = Completed
   - `0` = Not Completed
3. Removed duplicate rows.
4. Removed rows containing missing values.

After cleaning, the dataset contained **4,973 records**.

## Analysis

### Descriptive Statistics

The cleaned dataset was examined using descriptive statistics to understand the distributions of numerical variables.

Some key averages were:

- **Age:** 27.10 years
- **Study hours per week:** 6.80 hours
- **Videos watched:** 21.73
- **Forum posts:** 3.66
- **Assignment score:** 69.85
- **Quiz score:** 76.70
- **Engagement score:** 67.65
- **Final score:** 63.34

## Probability Analysis

The analysis calculated several probabilities:

- Overall course completion probability: **59.54%**
- Probability of belonging to the high-participation group: **47.90%**
- Completion probability among learners with above-average engagement: **90.81%**

Completion probability by learning mode was:

| Learning Mode | Completion Probability |
|---|---:|
| Blended | 69.13% |
| Instructor-led | 68.19% |
| Self-paced | 46.96% |

These results show a substantial difference between self-paced learning and the other two learning modes in this dataset.

## Key Findings

### Course Completion

Design had the highest completion probability among the analyzed courses. However, the difference between courses was relatively small, suggesting that completion is influenced by factors beyond course subject alone.

### Engagement and Learning Mode

Engagement was compared across blended, instructor-led, and self-paced learning modes using visualizations such as box plots.

### Study Time and Final Performance

The analysis found a strong positive relationship between weekly study hours and final score. The plotted data also showed that failing grades disappeared after approximately **8 hours of weekly study** in this dataset.

### Learners Needing Support

Learners categorized as **Needs Support** were examined according to their learning mode to identify segments that may benefit from additional attention.

The analysis also found that **86.2% of students did not need substantial support and had relatively good performance**.

## Dashboard

The notebook includes a dashboard titled **Online Learning Engagement Analysis** containing:

- Course completion probability
- Completion probability among highly engaged learners
- High participation probability
- Engagement score by learning mode
- Study hours vs. final score
- Learners needing support by learning mode
- Completion probability by course
- Forum-post distribution
- Performance-category distribution

![Online Learning Engagement Dashboard](dashboard.png)

## Technologies Used

- Python
- pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy
- Google Colab / Jupyter Notebook

## How to Run

1. Clone or download the project.
2. Place `Online_Learning_Engagement_Dataset.csv` in the same directory as the notebook.
3. Open `analysis_notebook.ipynb` using Jupyter Notebook, JupyterLab, or Google Colab.
4. Run the notebook cells from top to bottom.

## Purpose

This project demonstrates a complete exploratory data analysis workflow, including data cleaning, descriptive statistics, probability analysis, visualization, interpretation, and dashboard creation. The goal is to turn raw learner data into meaningful insights about engagement and academic outcomes.
