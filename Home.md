Welcome to the comp-525-project wiki!
Anthony/Jordy, April 11 2020 Motivation (one paragraph) - Anthony 
**Address clearly and precisely the following question: What specific investigation will the project carry out?** 

In this project, we will use the global vaccination data table to create a real data-driven estimate for how long it will take to fully vaccinate the United States and achieve herd immunity. This project will ONLY be concerned with data pertaining to the United States vaccination rates and times. It will not proceed with data from outside the United States population. This is in order to attempt to create a real timeline and expectations for when life will be "normal".

**Investigative Questions (itemized list of 4 items) - both team members (2 question per team member) State clearly and precisely FOUR questions that will guide your project work and give interesting insights into the data set.**

* When will the United States be fully vaccinated?
* What is the current rate of vaccinations?
* What is the current rate of full vaccinations?
* How many full vaccinations (in total) is enough for herd immunity?

**Methodology (2-3 paragraphs) - both team members (divide equitably) Describe the approach you will use to develop the project . Your description must include: Brief description of the data set the project will investigate (including source, size, organization, who contributed the data set, date of the most recent update) What kind of transformations and data structures you envision you will be using in carrying out the project work. Do not use vague statements. Credit is earned for being specific, precise, clear, and well-organized.**

This project will be executed using the COVID-19 World Vaccination Progress data sheet from Kaggle, a 15 column wide data sheet that includes data such as Calendar date, total_vaccinations, daily_vaccinations and people_fully_vaccinated_per_hundred are among the columns we will use. This data set is collected from our world in data merged from their COVID-19 GitHub repository, a global effort. We envision some necessary data manipulation to cut down the column count to a workable size and for the purposes of making our calculations. 

As for data structures, we will be using primarily dictionary and lists as well as the calculus python module in order to properly parse and segment the data into a readable and processable form. The dataset that we are using is updated daily, and can be reflected in said dictionaries and lists. Compatibility with up-to-date data is a useful feature we hope to implement. 

**Expected Results (2-3 paragraphs) - both team members (relates to questions) Describe what results you anticipate to get. Your description must refer to what results will be finally produced and how they will be presented.**

We expect the results of the project to be returned as a list, containing the total population of fully vaccinated people, the total number of unvaccinated people, the average rate at which vaccinations are occurring and a time extrapolation in days, weeks, months until herd immunity is achieved (67% of the population https://www.webmd.com/lung/what-is-herd-immunity#1).

We expect the results to be time-sensitive. This is because we can only work with data we currently have, and other vaccines and COVID-19 strains can possibly skew data. We can make estimates based on prior and current trends to reach a conclusion for odd cases as well. 

**New Python Packages/Modules (one paragraph) - Jordy (Team Member 2) Research and describe what Python packages/modules will be useful to your project. Your description must include: A list of helpful references with good examples.**

We will be importing unittest for efficient testing of modules. We plan on importing os and sys to implement unit testing. We plan on importing statistics to use the mean() function for predictive averages, as well as past and present averages. This is to get an idea of the curve. Packages that we will create include Covid-19 calculation source (src) files and Covid-19 calculation test (tst) files. The included module in src will be us_predictive_calc.py. Modules in tst will include test_total_pop_vaccinated.py, test_total_pop_unvaccinated.py, test_vaccination_rate.py, test_time_to_herd_immunity.py. 