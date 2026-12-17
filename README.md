# My First Data Analytics Project with Python: Exploring Human Trafficking Data

## Project Overview
Human trafficking is a complex issue that can involve different recruitment methods, forms of exploitation, and ways of controlling victims. I wanted to explore whether data could help identify patterns. For this project, I used records from the Counter-Trafficking Data Collaborative (CTDC), covering cases registered between 2002 and 2019.
The main goal was to explore victim profiles, recruitment relationships, exploitation types, control methods, and geographic patterns. I also wanted to understand how these findings could be relevant to risk identification in digital Trust & Safety environments.

## About Me
In my previous role, I reviewed user-generated content and assessed cases based on platform policies. Over time, I became interested in understanding how data could help identify patterns and support better decisions. That interest led me to start learning data analytics.

For my first project, I practise using Python, and learn how to turn raw data into findings that people can understand. I chose to explore human trafficking data because the topic connects with my interest in online safety and understanding how different risk indicators can be identified.
This article shares my experience working on the project, the steps I took, what I found, and what I learned along the way.

## Business Questions
I want to explore:
- Victim Profiles: Who is represented in the records, particularly in terms of age and gender?
- Reporting Trends: How does the number of recorded cases change across registration years?
- Recruitment and Control: What relationships with recruiters and what means of control are most frequently recorded?
- Risk Patterns: Do certain age groups, exploitation types, trafficking route classifications, or control methods appear together?
- Geographic Patterns: Which citizenship and exploitation-location countries account for the largest share of records?

## Goal
I want to find out what these records show about victims, recruitment, exploitation and control, and what a content moderator can learn from them. I also want to try a simple idea like "can a few indicators help sort cases by review priority?"

## Tools and Skills
Python and Tableau

## Key Findings
This project contained 48,801 historical human trafficking records from 2002 to 2019.
*   72.8% of the records are female and 20.9% involve minors.
*   Sexual exploitation is recorded in 67.34% of records with a known value, and forced labour in 37.44%. These use different groups of known records, so they should not be compared directly
*   Psychological abuse, restricting movement and threats are the most recorded control methods.
*   Six citizenship countries make up 82.2% of the records with a known citizenship.
*   Cross-Border records list more control methods (6.78 vs 3.56) and have more forced labour. Minors have more sexual exploitation.
*   After 2016, sexual exploitation and minors became a bigger share, while cross-border cases became less common. Part of this may come from changes in who reported the cases.
*   My tier idea puts 20.9% of records in Tier-0, 3.7% in Tier-1 and 75.3% in Tier-2. It is a practice exercise, and a Tier-2 record can still have serious warning signs.

## Recommendations

Based on the findings, there are several areas where Trust & Safety teams can improve their review process.

**1. Look at signals that appear together:**
Among the records with control information, several methods often appear together, such as psychological pressure, threats, restricted movement, and false promises. Relying on one keyword alone may not be enough to identify a potentially harmful situation. Reviewers should look at several signals together, such as a job offer, promises that sound too good to be true, document withholding, or pressure to move quickly or continue the conversation outside the platform.

**2. Put minors first:**
About one in five records involves a minor. The data also shows a higher share of sexual exploitation records among minors than adults (78.2% compared with 61.0%). This means cases involving minors need a clear escalation path and specialist review. They should not have to wait in the standard review queue.

**3. Do not focus only on strangers:**
Recruiters are not always strangers. Friends, family members, and intimate partners account for 58.3% of the known recruiter mentions. This shows that a harmful offer does not always come from an unknown account. It can also come from someone the person already trusts. Review guidelines should include these situations and use language that reflects local terms and context.

**4. Strengthen language and local market coverage:**
Six citizenship countries make up 82.2% of the records. From a Trust & Safety perspective, this suggests that language coverage should be considered when assigning review resources. Having moderators who understand the relevant languages, local slang, and coded expressions can help improve review accuracy and reduce the chance of missing important context.

**5. Use tiers to organise cases, not decide their outcomes:**
Severity tiers can help organise review queues, but they should not determine the final outcome of a case. Automation can support queue organisation, while cases with stronger warning signs should receive direct human review. Reviewers should also be able to escalate any case that raises concern, regardless of its assigned tier.

**6. Keep review guidelines up to date:**
Review guidelines need to change as new patterns and risks appear. Trust & Safety teams should hold regular policy refreshers and work closely with policy and legal teams to keep guidance clear and consistent. Regular calibration sessions can also help reviewers discuss case trends in each market, align their decisions, and identify new patterns earlier.

**7. Improve case documentation:**
Only 21.29% of records contain information about control methods. This limits how much can be learned from the available data. More complete and consistent case notes can help reviewers understand cases better and provide stronger information for future analysis. Better documentation also makes it easier to identify patterns that may otherwise go unnoticed.

## Links
- Medium article: https://medium.com/@a.nurputri76/my-first-data-analytics-project-with-python-exploring-human-trafficking-data-8e66189881c6
- Google Colab notebook: https://colab.research.google.com/drive/1vQHDKkvhcyyNlYIcXkHqIAaXd01DFsYj?usp=sharing
- Tableau Public dashboard: https://public.tableau.com/views/HumanTraffickingDataAnalysis/DashboardOverview?:language=en-GB&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link
- Dataset (Kaggle): https://www.kaggle.com/datasets/andrewmvd/global-human-trafficking
