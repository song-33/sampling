# Assignment: Questionnaire Design and Sample Evaluation

## Requirements

The goal of this assignment is to practice developing and evaluating sampling materials.

### Part A - Survey Design:

Select one of the scenarios below and design a survey to meet the need(s) outlined in the prompt.

1.	In two to three sentences, describe the purpose of your survey
2.	Describe your target population, sampling frame, sampling units, and overall sampling strategy.
3.	Write a 5-10 question survey to address your chosen scenario below.

##### Scenarios
1.	You work in the Human Resources Department at a large tech company. Over the past few months, the company has been experiencing a high turnover rate across many of its departments, specifically within the entry- and lower-level positions. The company wishes to understand why this turnover is happening, and what changes need to occur to improve employee satisfaction.
2.	You work for a Canadian national political party during a federal election. Throughout the campaign period, your party has seen relatively high approval ratings, but an opposing party is also polling favorably and may still have a chance to win the election. You are one month away from the election and you want to understand what voters want from your party and its leader in order to maintain your lead and eventually win the election.
3.	You are a student researcher in the sociology department at the University of Toronto. You are working on a research project that concerns the relationship between music taste and age. This involves both comparisons between different people of different ages and comparisons of the same individual at different ages during their lifetime. You wish to understand to what extent age influences music taste, specifically as it relates to perceptions of popular music. Your results will be written into an academic paper that you hope to publish.

### Part B - Survey Evaluation:

For the **Canadian General Social Survey on Giving, Volunteering, and Participating, 2018 (cycle 33)**, conducted by Statistics Canada find any and all available documentation for the data gathered and identify and describe the survey features indicated below.

1. Sample type
2. Sample size
3. Target population
4. Sampling frame
5. Survey mode(s) 
6. Timeline
7. Response rate
8. Weights
9. Data processing
10. Cleaning, imputation, etc
11. Sources of error
12. Limitations, known biases, etc
13. Link to documentation and any additional sources used


# Your Changes

## Part A - Survey Design: 

The number of your chosen topic: `#3`

Describe the purpose of your survey:
```
The purpose of my survey is to investigate the correlation between age and musical preferences, especially examining how how perceptions of popular music evolve over a person's lifetime and across generations. The data collected from the survey will be analyzed to identify trends in the exploration of new music, providing evidence for the link between age and music taste.
```

Describe your target population, sampling frame, sampling units, and observational units:
```
- Target population: adults currently residing in Canada, who engage with music listening at least once per month.
- Sampling frame: a national panel that includes demographic data on age, ensuring access to individuals outside the university.
- Sampling units:individual respondents that complete the survey.
- Observational units: same as sampling units in this context.
```

Your 5-10 question survey:
```
1. What is your current age in years? [input an integer number]
2. Which of the following genres best describes the majority of the music you listen to currently? [multiple choice]
	- pop
	- rock
	- R&B
	- hip-hop
	- country
	- jazz
	- classical
    - other(input a specific genre not mentioned above)
3. To what extent do you agree with the following statement: "The populate music released today is of lower quality than the music released when I was young." [multiple choice]
	- strongly disagree
	- disagree
	- neutral
	- agree
	- strongly agree
4. Reflecting on the music you loved when you were 16-20 years old, how often do you still listen to that music genre today? [multiple choice]
	- daily
	- weekly
	- monthly
	- rarely
	- never
5. How has your openness to exploring new music genres changed compared to 10 years ago? [multiple choice]
	- I'm much more open now
	- I'm somewhat more open now
	- My opennes has not changed
	- I'm somewhat less open now
	- I'm much less open now
6. When you listen to music today, which factor is the most important to you? [multiple choice]
	- novelty
    - nostalgia
    - social connection
    - mood regulation
    - other(input a reason not mentioned above)
7. How many hours per week do you listen to music? [multiple choice]
	- 0-2h
    - 3-5h
    - 6-10h
    - 10h+
```

## Part B - Survey Evaluation:

Identify and describe survey features:

```
1. Sample type: The survey used a cross-sectional design with stratified probability sampling. The ten provinces in Canada were divided into strata, and a rejective sampling approach was used to ensure enough volunteers were captured. 
2. Sample size: The survey had approximately 50,000 units. From this, about 40,000 invitation letters were sent to selected households.
3. Target population: All persons aged 15 years or older living in the ten provinces in Canada, excluding full-time residents of institutions.
4. Sampling frame: The survey combined landline and cellular telephone numbers from the Census and other sources from Statistics Canada.
5. Survey mode(s): The survey was multi-mode using Electronic Questionnaire (EQ) or Computer Assisted Telephone Interviewing (CATI).
6. Timeline: Data collection was from Sept 4, 2018, to Dec 28, 2018.
7. Response rate: 41.9%
8. Weights: WGHT_PER, which is the primary weighting factor for analysis at the person level, and Bootstrap weights, which are used for estimating variance and confidence intervals. Weights were adjusted to account for non-response and rejection.
9. Data processing: The survey used Social Survey Processing Environment (SSPE) as the system to manage the flow of data. The main processing steps include:
	(1) Data capture: merge data from EQ and CATI.
	(2) Coding: the open-ended responses were automatically or manually coded into standard classifications.
	(3) Linkage: data was linked to personal tax records for income data to reduce respondent burden.
10. Cleaning, imputation, etc: Edits were performed automatically and manually, including consistency checks and flow edits to ensure respondents followed the correct path. Imputation was carried out in nine steps using donor records. Various values were imputed, including personal/family income, formal volunteering, informal volunteering, and donation.
11. Sources of error: Sampling error, where variability arises due to observing a sample rather than the whole population; non-sampling error, including coverage errors (difference between the target and surveyed population), non-response errors, response errors, and processing errors.
12. Limitations, known biases, etc: 
	(1) Non-response bias: there is a risk that non-respondents differ significantly from respondents. To mitigate this, weights were adjusted, but the potential for bias remains.
	(2) Exclusions: the survey has no data for the Yukon, Northwest Territories, or Nunavut, and residents of institutions.
	(3) Response errors: respondents misunderstanding questions or providing incorrect information are another potential source of bias.
13. Link to documentation and any additional sources used:
	(1) General Social Survey (Cycle 33): Giving, Volunteering and Participating - User Guide & Microdata File [https://www150.statcan.gc.ca/n1/en/catalogue/45250011]
	(2) GSS GVP Cycle 33 Description [https://www23.statcan.gc.ca/imdb/p2SV.pl?Function=getSurvey&Id=796234]
	(3) Survey on Giving, Volunteering and Participating [https://www23.statcan.gc.ca/imdb/p2SV.pl?Function=getSurvey&SDDS=4430]
```

## Rubric

-	All required components are present and complete **Complete / Incomplete**
-	Choice of sampling strategy for Part A is justified and related to survey purpose **Complete / Incomplete**
-	Information for Part B is complete and correct **Complete / Incomplete**

## Submission Information

🚨 **Please review our [Assignment Submission Guide](https://github.com/UofT-DSI/onboarding/blob/main/onboarding_documents/submissions.md)** 🚨 for detailed instructions on how to format, branch, and submit your work. Following these guidelines is crucial for your submissions to be evaluated correctly.

### Submission Parameters:
* Submission Due Date: `23:59 - 14 January 2026`
* The branch name for your repo should be: `assignment-2`
* What to submit for this assignment:
    * This markdown file (a2_survey_design_and_evaluation.md) should be populated and should be the only change in your pull request.
* What the pull request link should look like for this assignment: `https://github.com/<your_github_username>/sampling/pull/<pr_id>`
    * Open a private window in your browser. Copy and paste the link to your pull request into the address bar. Make sure you can see your pull request properly. This helps the technical facilitator and learning support staff review your submission easily.

Checklist:
- [x] Create a branch called `assignment-2`.
- [x] Ensure that the repository is public.
- [x] Review [the PR description guidelines](https://github.com/UofT-DSI/onboarding/blob/main/onboarding_documents/submissions.md#guidelines-for-pull-request-descriptions) and adhere to them.
- [x] Verify that the link is accessible in a private browser window.

If you encounter any difficulties or have questions, please don't hesitate to reach out to our team via the help channel in Slack. Our Technical Facilitators and Learning Support staff are here to help you navigate any challenges.
