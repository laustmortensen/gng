## Cases in Goose\&Gander

### General data for description of population and subgroups
From project description: "The data cover demographics, education, crime, labor market and income, use of health and social services. The data will also include linkages between individuals through households, marriage/extended family, school/education, work and neighborhoods."
* Demographics: population data (psd_befolkning, lifelines)
    * Adress/region?
    * Family type/relationship status?
* Education: (psd_hoejste_fuldfoert_udd)
* Income/connection to job market/Occupation (psd_ras, other?)
* Health (LPR, LMDB)
    - both use of health services and medication? just for some analyses?

### Generelle spørgsmål
* Skal vi bruge andre variable på tværs af analyser end data fra de ovenstående kilder?
* Til tidsperioder af data for hver case: hvor meget data skal transformer-modellen bruge, og hvor meget skal de enkelte analyser bruge?

### Data for specific cases
* Case 1:
    - MFR (1977-2023)
    - CPR (PSD_FOEDTE 1986(71)-)
* Case 2:
    * Crime data (charge, conviction)
        * psd_kri_sigtelser, psd_kri_afg (2005-2021)
        * KRSI/KRAF (1980-2023/2024)
* Case 3:
    * NEET-variable (PSD_RAS (2008-?))
        - We can create our own variable before this time period but would need AMR to get a longer period of time (4 weeks per OECD definition of NEED)
    * Psychiatric data (LPR (?))
* Case 4:
    - IVF (1994-2024)
    - Birth data (see case 1)
    - Income (part of general data)
        - do we need more income information?
* Case 5:
    - CRC-data (2014-2023(?))
        - First round of screening invites in 2014-2017, second round during 2017(?). Data until 2023?
        - Both for person and partner
    * Data on use of GP and dentist and other health care services?
        * We need to account for previous colon-related diagnoses and referrals from a GP?
    * "screening" information from LPR
* Case 6:
    * The Labour Market Registry
        * measured monthly
    * The National Prescription registry (LMDB)
        * measured daily

### Spørgsmål til hver case
* Case 1:
    - Forvirret over dataperiode her, bare så længe som vi har MFR? Eller baseret på analysen over faldende feritilitet for kortuddannede? Kan kun se fra beskrivelsen, at data skal prediktere på perioden i GGS (marts-juni 2021)
    - Skal vi brug det danske GGS-data også?
* Case 2:
    - Kun mænd ligesom artiklen, vi baserer definitioner på? 
    - Hvad er vores "treatment"? Og hvis vi ikke har et, hilken tidsperiode skal vi så bruge? Artiklen kigger på "1980-2005 on a cohort of men born in 1965-1985", og de definerer "criminal recidivism" som ny kriminalitet inden for 12 måneder af treatment
* Case 3:
    - Er denne her tidsperiode begrænset af noget udover datas tilgængelighed?
        - NEET-variabel findes fra 2008, men vi kan selv danne gruppen før det
    - Hvor lang skal perioden være for at kunne kigge på "long-run wage income" og udgang fra NEET-gruppen?
    - Skal vi også bruge psykiatrisk data som en del af outcome eller indgik det kun i studier af heterogeneitet?
    - Hvor hyppigt skal data være opdateret? Årligt, månedligt etc.
* Case 4:
    - Påvirker barselsreformen fra 2022 det her?
    - Se case for kommentarer om periode
* Case 5:
    - Hvilke data skal vi bruge andet end cancer-screening? Cancer-data fra LPR?
    - Når vi bruger introduktionen af programmet (2014-2017) i analysen, hvordan fungerer det så med at have data før dette til transformer-modellen?
* Case 6:
    - Har vi brug for at have data så granulært som Cremers-artiklen bruger det?
    - Er der nogen nye pensionsreformer, der påvirker perioden for denne her analyse?

#### Notes on data:
- Pre-2008, labor data is only collected anually 
- We want our population to be a subset of people in lifelines
- Database project for analysis data: D222506 - Goose

### Case 1: The chance of becoming a mother among women in the fertile age

* Purpose: perform analyses of the chance of becoming a mother among women in the fertile age
* Additional: 
    * educational differences in fertility trends
    * data until 2023? (end of MFR)
    * "outcome of pregnancy will be defined using classic demographic definition of (demographic) nulliparity and live births"
    * "finetune the transformer model to predict fertility intentions in the Gender and Generation Survey"
        - Do we use this dataset or corresponding registry data?
* Data: 
    * Danish Medical Birth Register (births), Central Person Register (also births?)
    * Education in more detail than used for all analyses?
    * Danish GGS questionaire data?
* (Fallesen P., Mortensen, L. H., 2024)
* (Simonsen et al., 2021) - we want to predict fertility intentions in this study

#### Data collection and access (Simonsen et al., 2021)
"The Danish GGS was collected as a web-based survey by Statistics Denmark between March 15th and June 10th
2021...  The target population for the Danish GGS was legal residents of Denmark age 18 to 49. At the time of the of the data collection the total pool of legal residents of Denmark within the age range of 18 to 49 was 2,359,801 individuals... A total of 42,116 individuals were invited to participate in the Danish GGS... A total of 10,268 responses were collected resulting in an overall response rate of 24 pct. Among the 10,268 collected responses, 7,275 (71 pct.) were complete responses and 2,993 (29 pct.) were partly complete responses."

"B. For users interested in linking the data to Statistics Denmark's registry data: data must be obtained 
from the Danish National Archives. See also section on Linkage to registry data from Statistics 
Denmark. A total of three datasets are available at the Danish National Archives: 
* rffggp2020_svar
    * Contains all survey responses, both those completed and those partially completed (N = 10,268). 
    * The full list of variables and corresponding coding of answers are available in the questionnaire. Thus, the questionnaire doubles as codebook. 
    * Individual level population weights are provided in the variable "pervgt". It is strongly recommended to apply this population weight when using the Danish GGS 2020. See also section on Representativeness.
* rffggp2020_stik
    * Contains all invited participants (N = 42,116).
* rffggp2020_pop
    * Contains the full population of 18-49-year-old legal residents of Denmark at the time the sample was drawn (N = 2,359,746)"

### Case 2: Criminal recidivism

* Purpose: examine recidivism risk among those with a prior criminal conviction
* Additional: "illustrate both the predictive accuracy and the biases of these types of predictions, e.g. if the accuracy is poor and/or very different for different groups of individuals (we expect small subgroups with internal heterogeneity)"
* Data: 
    * Crime data (charge, conviction)
        * psd_kri_sigtelser, psd_kri_afg (2005-2021)
        * KRSI/KRAF (1980-2023/2024) 
* Population: 
    * Only men?
    * Choose a cohort rather than a period of convictions?
    * Do we limit the population based on type or number of convictions?
* Definition of recidivism: From (Andersen et al., 2015), recidivism is defined as comitting a new crime (leading to conviction) within a 12-month follow-up period.
    * They view the follow-up period as 12 months post treatment (marriage) - do we have a treatment or just 12 months after original crime. How does incarceration play into this?
* (Kleinberg et al., 2018)
* (Andersen et al., 2015)

#### Time periods in (Andersen et al., 2015):
The article uses data from 1980-2005 on a cohort of men born in 1965-1985 (they are 15 by 1980). They only include men with at least one conviction before 2000 (leaves five years for recidivism) who can be found in the registry for at least three years before treatment (here marriage). They exclude men sentenced to undergo psychiatric treatment and men for whom they had incomplete information on their future spouse.

#### Definition of recidivism from (Andersen et al., 2015):
"Our dependent variable was a binary indicator of criminal recidivism, measured as whether or not a person had committed new crime during a 12-month follow-up period, and we considered only offenses that
eventually led to conviction. ...  only the offense needed to occur during the first 12 months following the marriage date; the conviction did not." \
"The men in our control group did not have an actual treatment date (because they did not marry), and we therefore assigned these males the pseudotreatment date of 1/1/2003 and observed their criminal activity during the subsequent 12 months (until 1/1/2004). ... Note that we observed the 1-year recidivism of the control group for the calendar year (2003) that lay in the middle of the period in which we observed the 1-year recidivism of each person in the treatment group (2001–2005)." 

#### Covariates in (Andersen et al., 2015):
Covariates specifically for marriage: cohabitation, childbirth

Other covariates: age, labor market affiliation, income, educational attainment, ethnicity, geographic location, and an indicator of whether the man comes from a single-parent household\
"We measured labor market affiliation as the mean unemployment rate during the previous 3 years, income as mean annual income during the previous 3 years—including the squared mean income to give more weight to income in the propensity score—and educational attainment as years of education. Regarding ethnicity, we distinguished among Western immigrants, non-Western immigrants, and people of Danish origin. We measured geographic location as the population density in the municipality of residence. Last, we indicated whether the man grew up in a single-parent household by measuring the parents' marital status when he was 15."
* Geographical location (municipality population density) and parents' marital status are the only variables not in the general covariates fro project

Criminal history: \
"We included age at criminal onset, an indicator of prior imprisonment, and the number of convictions within each of the 3 years prior to the marriage."\
"... we included information on the number of previous convictions of violating the law on illicit drugs"


### Case 3: Outcomes in adulthood among 16-24-year-olds not in education, employment or training (NEET)

* Purpose: look at predictors of exiting the group, i.e. transitions into education, employment or training
* Additional: 
    * Consider differences within the group in long-run wage income
* Data: 
    * Wage data
    * NEET indicator in PSD_RAS
        - Exists for 2008-?
        - Only annual?
    * what data is needed here to show heterogeneity of the group?
    * do we include psychiatric data as well?
* (Reiter \& Schlimbach, 2015)
* (Kleif, 2021) 
* (Statistics Denmark, 2024)
* Metodenotat: https://www.dst.dk/Site/Dst/SingleFiles/GetArchiveFile.aspx?fi=arbe&fo=neetindi--pdf&ext=%7B2%7D 

#### Definition from DST 
"...indikatoren beregnes i AMR for unge mellem 16 og 24 år, og de unge defineres som NEET, hvis de er uden for beskæftigelse på opgørelsestidspunktet (ultimo november), og ikke har været i uddannelse de seneste fire uger op til opgørelsestidspunktet."

#### Definition from (Statistics Denmark, 2024)
"I analysen kategoriseres 16-24-årige unge som ikke-aktive, hvis de hverken er i lønnet beskæftigelse
den sidste uge i november eller har været indskrevet på en formel uddannelse i sidste uge i november
eller de tre foregående uger, jf. Danmarks Statistiks metodenotat. Dette opgørelsestidspunkt er valgt,
fordi det vurderes at være mindre sæsonpåvirket end andre tidspunkter i løbet af året."

#### Population from (Kleif, 2021) 
"I construct a study population from a randomly selected 10 per cent population sample of individuals born between 1982 and 1989 (inclusive). Using a unique personal identification number, I link this initial sample of 62,639 individuals with the DREAM-register, administered by the Danish Agency for Labour Market and Recruitment. The DREAM register contains weekly information on labour market affiliation, active labour market interventions and receipt of welfare benefits. Finally, I supplement the dataset with information on educational activity from the Danish longitudinal student register and the Danish longitudinal educational registers, both administered and provided by Statistics Denmark."

"Based on the NEET definition used by Eurostat and Statistics Denmark, measuring the NEET rate as the number of young people not in employment, education or training divided by the total population of young adults, those with a NEET occurrence (measured during November each year) between ages 16 and 24 were then selected."

"Further reduction involved deselecting individuals who died during the observation period (44), individuals staying abroad for more than 12 months (10,121) as well as a few with missing information on ethnicity (4)... This sample also holds sociodemographic information on gender, ethnicity, education level (at age 24) and family status (at age 16). "

### Case 4: The effect of parenthood on income 

* Purpose: estimate the heterogeneous treatment effects of parenthood on wage income
* Additional:
    * Use in vitro fertilization (IVF) as an instrumental variable
    * Weile et al. population time: entered parenthood bewteen 2002-2010
        * they look at data for 5 years before and 10 years after - so if we have data until 2023, we can move it to 2005-2013 (or shorter e.g. 2008-2013)
            * We need information on employment and ATP for this post-birth period
        * They start in 2002 due to a major reform in parental leave in 2002
            * Would the most recent reform in August 2022 also affect the analysis?
* Data:
    * IVF
    * Birth data
    * Income data
* (Lundborg et al., 2017) - follow this one...
* (Athey et al., 2019) - ... combined with this method
* (Weile et al., 2024; Adams et al., 2024) - base it on Weile, just with less classical subgroups and using a different method (IVF as IV), start with the same time period but consider later and shorter

#### Methodology and population (Weile et al.)
"First, we... use the conventional event study approach to estimate the child penalty. We segment the analysis based on hypothesized subgroups to explore heterogeneity in the child penalty. Next, we propose to use a machine learning (ML) approach, causal forest, to conduct a data-driven exploration of heterogeneity in child penalties. While the hypothesized subgroup approach only allows focusing on specific pre-defined characteristics at a time, the ML approach allows us to study how the interaction of various characteristics and thresholds relates to the child penalty."
* See article for ML method description (honest causal forest)

"Throughout this paper, our sample consists of individuals who have entered parenthood... Consequently, the causal interpretation of the estimated child penalties applies to parents and not the entire population... we have chosen to limit our study to look at the difference in the impact of children between mothers and fathers"

"Finally, our sample is sensitive to the sample restrictions imposed in Table 2. For example, we include only individuals who enter parenthood in the age span between 20-45 years old, like in Kleven et al. (2019b). This restriction implies that the youngest individuals in our sample are 15 years old at event time t = -5 as we observe all individuals in the five years prior to childbirth."

Population sample restriction (Table 2):
* All individuals from the BEF population register
* Excluding individuals with ambiguous or missing gender and birth year information
* Excluding individuals who have not yet entered parenthood
* Excluding same-sex couples and children with more than two registered parents
* Keeping individuals who enter parenthood in 2002-2010
* Keeping individuals who enter parenthood between 20-45 years of age
* Excluding individuals with missing income information in one or more years in the event window t = {-5, ... ,10} around the first 
childbirth
* Excluding individuals for whom their child does not have both parents observed in the sample
* Deleting couples for whom labor market status is missing for either one or both members
* Deleting couples for whom education is missing for either one or both members

"... our study examines a more recent 
sample of parents with children born in the period 2002-2010. The reason we start the analysis 
from 2002 is that a major reform of the parental leave system came into force from March 7th, 
2002... At the other end of the data period, to ensure that we have least 10 years of post-birth information 
on labour market outcomes, and since information on employment and employer contributions 
(ATP) is only available until 2020, we stop at the 2010 cohort."

"... we define the three margins of earnings: hours worked, hourly wage, and participation in the labour market. We construct the labour market outcomes using the individual ATP contribution"

### Case 5: The effect of screening for colorectal cancer 

* Purpose: examine the effect of colorectal screening
* Additional: 
    * Screening introduced in 2014, primary outcome is colorectal cancer, which develops from colonic adenomas 
        * First round of screening invites in 2014-2017, second round during 2017(?). Data until 2023?
    * We want to look for positive CRC result, not positive FIT result? Stage IV specifically?
    * Article looks at person-years as well as number of people
* Questions:
    * Do we not use the introductiong of the screening as an instrumental variable? It seems like they don't do that in the article, they just look at screened women.
        * Actually, women pre-screening are used to construct counterfactuals and estimate effects of screening: "To construct these counterfactuals and estimate the health effects of screening, we use a natural experiment produced by the widespread introduction of breast cancer screening in Denmark from 2007-2010." 
* Data:
    * Danish Cancer Registry
    * Danish clinical quality databases (?)
    * Data on use of GP and dentist and other health care services
        * We need to account for previous colon-related diagnoses and referrals from a GP?
* (Daysal et al., 2024) - we follow this approach but on different data
* (Helsingen, L. M., \& Kalager, M., 2022) - identification of cancer?
* (Pallesen et al., 2022) - information on database

#### Population construction (Daysal et al.)
"Our sample is constructed as follows. Over the period 2004-2019, we identify in each year women with no invasive breast cancer history aged 50-69-the age range targeted by the nationwide program. We restrict our analysis to women living in regions of Denmark that did not have existing screening programs, which account for 75% of women in the target age range across the country. Our data frame covers a total of 8,580,783 person-years and 973,310 women. Out of these observations, 4,945,009 occurred starting in 2011, after the mammography screening introduction had concluded."
* screening introduced in 2007-2010 but they have data from 2008-2016

#### Model traing and comparison (Daysal et al.)
"We randomly split our main sample into a 50% training sample and 50% evaluation sample. We split the data by individual so each woman appears solely in either the train or evaluation sample. We develop and evaluate the performance of our cancer risk models on a subsample of 441,515 women aged 50-69 who were screened through the population program in 2009 and 2010."\
"We train gradient-boosted trees using age, family history, nulliparity, age at first birth, and 581 variables that correspond to previous medical and prescription claims... We train models using the XGBoost library... We select hyperparameters for each model across each outcome variable and each set of features using five-fold cross-validation on the training sample. We conduct a grid search over the maximum tree depth, which we vary from two to five, and the learning rate, which we vary from 0.001 to 0.1 across a logarithmic five-parameter grid. During training, we set the XGBoost parameter for positive weight scaling so that the positive and negative labels are balanced in the training set."

#### Study population for paper on colorectal cancer (Pallesen et al.)
"The national CRC screening programme in Denmark invites
all individuals in the age group 50-74 years to be screened. People are invited biennially. However, the first round was conducted over four years in 2014-2017, while the biennial invitations were introduced in the second screening round, which began during 2017. In this study, we included all firsttime invitees, regardless of whether the invitation was received in the first or in the second screening round, from 1 March 2014 to 31 December 2017. We excluded individuals who had been diagnosed with CRC prior to the invitation (as most of these are enrolled in a cancer follow-up programme), as well as individuals diagnosed with Crohn's disease and ulcerative colitis (as their participation depends on recommendations from their GP). Additionally, we excluded individuals who died before receiving the invitation and individuals who died or emigrated within three months of the invitation and did not participate"

#### Outcome measures (Pallesen et al.)
"Five outcomes were addressed: participation, positive FIT test result, colonoscopy compliance, CRC diagnosis, and cancer stage at diagnosis. Participation was defined as returning a stool sample to the laboratory for testing at any point after receiving the invitation, however, at the latest on 31 December 2018. A positive FIT test was defined as a stool sample with high levels of haemoglobin defined as 100 ng/ ml faeces (equal to 20 mg hgb./g faeces). Colonoscopy compliance was defined according to the annual national report by the Danish Colorectal Cancer Screening Database as complying to further diagnostic procedures (colonoscopy, CT, or sigmoidoscopy) within two months of receiving a positive FIT test... we used data from the Danish Colorectal Cancer Screening Database to determine cancer stage at the time of diagnosis using the UICC classification"

#### Covariates (Pallesen et al.)
"As covariates we included age, sex, regional residence,
migration status, birth country, marital status, income, highest attained educational level, partner's screenings status, and use of health services including consultations with a general practitioner (GP) or dentist. Birth country was split into three categories (1) Denmark, (2) other Western, and (3) non-Western. Marital status differentiates between being in a relationship and being single, whereas being in a relationship covers individuals who are married or in a cohabiting relationship. Income was divided into five categories: one for each income quartile, with the first quartile consisting of individuals with the lowest income; plus a category consisting of individuals with unknown income. Use of healthcare services (GP and dentist) was determined based on utilisation during the entire year prior to the time individuals were invited to screening and dichotomised into a binary variable with 0 consultations and 1+ consultations."


### Case 6: The effect of early retirement on health 

* Purpose: use the introduction of birthdate-based cut-offs for eligibility for an early retirement scheme to identify the effect of retirement on a set of outcomes 
* Additional: outcomes are (GP visits, hospital contacts, use of specialists, drug use, polypharmacy)
* Data:
    * The Labour Market Registry
        * measured monthly
    * The National Prescription registry (LMDB)
        * measured daily
* Population:
    * Do we just want the exact same population as in Cremers et al.?
* (Cremers et al., 2024) 
* (Nielsen, N. F., 2019) - I don't have access to this one

#### Birth-date based cut-offs for eligibilty for early retirement in Cremers et al., 2024
"To identify first stage responses, we exploit increasing 
eligibility ages for public pensions, and particularly ERP [Early Retirement Pension]. Since its announcement in 2006, eligibility ages increased gradually depending on cohort specific increases in life expectancy. The reform entails that individuals born in 1953 or earlier can retire into early retirement at age 60 whereas 
for individuals born in 1954 or later this age is gradually increased."
- ERP age increases by half a year every 6 months increase in birth cohort until ERP age is 64 for birth cohort ending in 31-12-1962. After this ERP is based on life expentancy. 
- This is the 2006 retirement reform.


#### Time periods in Cremers et al., 2024
"We focus on eight cohorts born between 01-01-1950 
and 31-12-1957 and living in Denmark between ages 57 
and 63 (58 and 62 for the 1950 and 1957 cohort). The first 
four cohorts are unaffected by the ERP reform and the last 
four experience increasing eligibility ages. We follow all 
eight cohorts half a year before and after age 60 for the main analysis and the 1951–1956 cohorts three years before and after age 60 in a long-term analysis. We exclude individuals that already retired at the start of the observation period, that receive income from (part-time) work next to retirement benefits or who receive disability pension or ERP for individuals previously employed in “flex jobs” [25], a type of subsidised employment, between age 60 and 60.5 (N = 105,565)."


#### Covariates in Cremers et al., 2024
"From the registries, we obtain directly or derive the following variables:\
**Sex (S)**: A dichotomous variable (male or female) used as a covariate.\
Year of birth (YOB): This variable is derived from the 
birthday of an individual. Year of birth is transformed to a dichotomous variable (pre 1954 or during/post 1954) and used as the instrument in the IV analysis.\
**Labour market status**: This is the monthly labour market status of an individual. It is used to exclude individuals receiving certain types of pensions from the analysis (see the data and sample section) as well as identify those individuals that receive early retirement pension (see below). The monthly labour market status of an individual is determined by the status that covers most hours during that specific month. Data for this variable are only available from 2008 
onwards.\
**Retirement (ERP)**: The dichotomous exposure indicating whether an individual retired between age 60 and 60.5. The month of retirement is defined as the first month in which any type of pension was received. Note that individuals may 
be (part-time) employed whilst also receiving full-time (148 hours per month) pension.\
**Occupation type (O)**: A categorical covariate indicating 
the type of occupation between ages 45 and 55. It covers four 
types: blue-collar, lower white-collar (white-collar occupations requiring a short tertiary education), upper white-collar (white-collar occupations requiring medium to long length tertiary education) and none for individuals without a type of occupation (unemployed or not living in Denmark at age 45–55). By stratifying our samples into blue-collar, lower and upper white-collar occupations, we follow a long tradition of analysing health effects to these specific types of occupations (e.g. the Whitehall studies which investigated differential health outcomes for public employees at different seniority levels, e.g. [21]). As people could have many job switches between age 45 and 55, we assign the type of occupation for the longest employment spell. **We exclude individuals whose longest held occupation was in the military (N = 2106)**. We use occupation type at ages 45–55 instead of right before retirement, since work-related health problems treated by medication are likely to have developed over the course of a longer period and may have necessitated a change of occupation long before retirement. Using occupation type at these younger ages avoids potential endogeneity problems. Note that individuals suffering from work-related health issues earlier in their life are more likely to receive disability pension and will therefore partly be filtered out (see Data and Sample Section). Additionally, these measures cover a time period of which at least half lies before the announcement of the reform in early retirement pension for 7 out of the 8 cohorts.\
**Medication history (MH)**: This is a four-level categorical variable used as a covariate (0, ≤ 7, ≤ 31 or > 31 Daily Defined Doses (DDD) on average per month) indicating the amount of medication used during the 6 months before age 
60.\
**Medication use (MED)**: This is a dichotomous variable used as an outcome indicating either overall medication use, use of **painkillers**, **hypertension medication** or **mental health medication** (depending on the analysis) in the six months after age 60. For the long-term analysis, we look at medication use 3 years after age 60. The choice for these three types of medication is motivated by the purpose of these medication types to treat conditions that are tied to specific occupations, as well as evidence from both the occupational health and retirement literature suggesting their importance (see the Supplement for an overview of this literature and a motivation). A description of the most frequently used types of prescription medication for individuals aged 58-63 as well as the precise Anatomical Therapeutic Chemical (ATC) Classification System codes can be found in the Supplement."