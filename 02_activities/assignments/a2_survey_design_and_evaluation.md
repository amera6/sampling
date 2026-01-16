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
The purpose of the survey is to estimate how age is associated with music taste and perceptions of popular music, both between people currently and within people (self-reported change across life stages). The results will be used to produce population-level estimates that are relevant and comparable across age groups and across time.
```

Describe your target population, sampling frame, sampling units, and observational units:
```
- Target population: Adults living in Ontario (ages 18–80), regardless of student status
- Sampling frame: An address-based frame from a maintained list of residential mailing addresses across Ontario. This seemed ideal because mail/email lists can suffer from coverage problems when contact info is incomplete/outdated. 
- Sampling units: first it would be household/address; then an individual adult respondent would be selected within the household
- Overall sampling strategy: Stratified sampling by age group (e.g., 18–24, 25–34, 35–44, 45–54, 55–64, 65–80) to ensure completeness across ages (and then weight back to population totals). Invitation by mail with an online survey option, plus phone follow-up for nonresponders. To minimize the rate of non-response, I would prioritize clear consent and information, provide small incentives, and conduct follow-up reminders.
```

Your 5-10 question survey:
```
1. What is your current age (years)?
2. How often do you listen to music on a typical day? [0–15 min / 16–30 min / 31–60 min / 1–2 hours / 2+ hours]
3. In the past 30 days, how often have you listened to current popular music (e.g., today’s Top 40/viral hits)? [Never / Rarely / Sometimes / Often / Very often]
4. Overall, how much do you like current popular music? [5-point Likert scale]
5. Which 3 genres best describe what you listen to most right now? [Pick up to 3; Pop / Hip-hop/Rap / R&B / Rock/Metal / Indie / Electronic / Country / Classical / Other]
6. Thinking back to when you were about 12–15 years old, did you feel you had a personal music taste at that time? [Yes / No / Not sure / Don’t remember]
7. When you were about 10–12 years old, what genres did you listen to most (or feel most drawn to)? [Same list as Question 5]
8. At ages 10–12, how did you usually hear music? [Parents / Siblings / Friends / Radio / YouTube / Streaming / Video games / Other / Don’t remember]
9. Thinking back, what genres did you listen to most at age 15–17? [Same list as Question 5]
10. Compared with earlier in life, how has your enjoyment of current popular music changed? [Much lower now / A bit lower / About the same / A bit higher / Much higher now]
```

## Part B - Survey Evaluation:

Identify and describe survey features:

```
- Sample type: This is a probability sample survey with a cross-sectional design. The sample is stratified geographically. One eligible household member was randomly selected per sampled household. 

- Sample size: The field sample is approximately 50,000 units. Around 40,000 invitation letters to the electronic questionnaire were sent. They expect around ~24,000 questionnaires to be completed. 

- Target population: Persons aged 15+ in the 10 provinces, living in private households. Individuals who were institutionalized on a full-time basis for at least 6 months. Residents of the 3 territories were also excluded.

- Sampling frame: The frame created using several linked sources, specifically Census, administrative data, and billing files

- Survey mode(s): Electronic questionnaire (online and self-complete) and computer-assisted telephone interviewing. Respondents could complete in English or French. 

- Timeline: The reference period was the past 12 months preceding the interview date. Data collection occurred 2018-09-04 to 2018-12-28. The data was released January 26, 2021.

- Response rate: The overall response rate was 41.9%

- Weights: The person-level analysis weight is coded as "WGHT_PER", and it is the basic weighting factor. The bootstrap weights are also provided. To improve representativeness, the weights were adjusted further, such as being calibrated to age-sex groups by province.

- Data processing: The processing workflow used a generalized processing environment (SSPE). Manual and automatic edits were conducted. Quality evaluation included: change-over-time checks, cross-tab verification, and comparison with similar data sources. 

- Cleaning, imputation: Imputation was primarily done using a nearest-neighbour style.  Mean imputation used when donor imputation wasn’t possible. Imputation was carried out in nine steps.

- Sources of error: Non-sampling error (imperfect coverage, non-response at the household- and individual-level, response errors, processing errors). Coverage limitations were explicitly noted, such as households without telephones were excluded from the survey population, and some telephone services were not covered by the frame (potential bias if excluded groups differ). 

- Limitations, known biases: Low response rate (41.9%) raises risk of nonresponse bias, even with weight adjustments. Coverage exclusions such as territories, institutional residents, households without telephones, etc.; each can limit generalizability to all Canadians. Issues around self-reporting could also arise (recall, social desirability bias), especially around donating/volunteering. Objections to linking the survey results to income can introduce differential missingness if people who object differ systematically from those who consented.


Sources:
https://www23.statcan.gc.ca/imdb/p2SV.pl?Function=getSurvey&Id=796234 "Surveys and statistical programs - General Social Survey - Giving, Volunteering and Participating (GSS GVP)"

https://www150.statcan.gc.ca/n1/en/catalogue/45250011 "General Social Survey (Cycle 33): Giving, Volunteering and Participating Public Use Microdata File Documentation and User Guide"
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
- [ ] Create a branch called `assignment-2`.
- [ ] Ensure that the repository is public.
- [ ] Review [the PR description guidelines](https://github.com/UofT-DSI/onboarding/blob/main/onboarding_documents/submissions.md#guidelines-for-pull-request-descriptions) and adhere to them.
- [ ] Verify that the link is accessible in a private browser window.

If you encounter any difficulties or have questions, please don't hesitate to reach out to our team via the help channel in Slack. Our Technical Facilitators and Learning Support staff are here to help you navigate any challenges.
