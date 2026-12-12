README - Performance in Sports Psychology

Authors
Frawley, Eric - University of California, Los Angeles
Moylan, Claire - University of California, Los Angeles

––––––––––––––––––––

Description

We created a dataset for the domain of performance in the field of sports psychology to analyze thematic trends and data availability within the field’s current research. We compiled data from 52 articles over a ten-week period to discover the accessibility of the data used by the articles and investigate which data repositories were most commonly used for data sharing. Through this investigation it was revealed that the datasets had minimal accessibility and were mostly limited to papers that were financially funded by a program or institution.

Our Data Curation Profile (DCP) was completed as a final project for the graduate-level class Information Studies 262A: Data Management offered within the School of Education & Information Studies (ED&IS) at the University of California, Los Angeles (UCLA). This class was completed to fulfill the course requirements for the Master of Library & Information Science (MLIS) program in the School of ED&IS.

Key Terms: sport psychology, mental health, performance, athletic performance, mental training

––––––––––––––––––––

Date: December 2026

––––––––––––––––––––

Data Dictionary

TERM: Searcher
DEFINITION: The name of the individual who compiled the data for each journal article.

TERM: DOI/URL
DEFINITION: The permanent link and identifier to access the article online.

TERM: Title
DEFINITION: The title of the journal article as it was written.

TERM: Author(s)
DEFINITION: The individuals credited with the writing and development of the journal article.

TERM: Journal Name
DEFINITION: The name of the entity the journal article was published in.

TERM: Publication Year
DEFINITION: The year the journal article was published in the journal.

TERM: Country
DEFINITION: The place(s) the author(s) are associated with via their university or other organization.

TERM: Keywords
DEFINITION: The list of thematic terms listed at the beginning of the article describing the main and recurring topics of the article. Often identified with "Keywords."
CODES:
- Not provided: The article did not list keywords.

TERM: Data Collected
DEFINITION: The topics being measured and studied in the article.
CODES:
- No Access: Access to the article changed, so the type of data collected could not be verified.

TERM: Methods
DEFINITION: The processes, tools, and modes of analysis the researcher(s) used to collect the data being studied.
CODES:
- No Access: Access to the article changed, so the type of method(s) used could not be verified.

TERM: Data Deposited
DEFINITION: Terms used to describe the levels of access to the data collected by researchers. Derived from Federer et al. (2018).
CODES:
- Access Restricted: Mentions ethical, legal, or privacy restrictions, or the data are owned by a third party that restricts access.
- In SI: Data are reported in Supplemental Information or Supplementary Materials.
- None: Data is not deposited.
- Repository: Data are named in an accessible location, such as a repository, public website, or document file.
- Unknown: Access to the article is restricted, so data availability cannot be determined.
- Upon Request: Author or other entity must be contacted to access data.

TERM: DOI/URL of Data Deposited
DEFINITION: The permanent link to access the data repository the collected data was made available in.

TERM: Data Repository
DEFINITION: The name of the online data repository the researchers published their data in.

TERM: DOI of Cited Data Paper
DEFINITION: The permanent link or identifier to access the cited data paper.
CODES:
- None: The article did not include a cited data paper.

TERM: Funding Source
DEFINITION: The name of the grant, institution, or other provider of funding for the research reported on in the journal article.
CODES:
- None: The study did not receive funding.
- Missing Statement: The study did not have a funding statement within the article.
- Indeterminable: Access to the article changed, so a funding statement could not be verified.

TERM: Journal Data Availability Statements/Requirements
DEFINITION: The journal’s policy for data sharing, FAIR-compliant data, or the inclusion of a data availability statement (DAS).
CODES:
- None: The journal does not require a data availability statement or data sharing.

––––––––––––––––––––

Project Planning

We gathered data from a total of 52 academic articles through the use of the key phrase “Sports Psychology Performance” and primarily used the UCLA Library Catalog and databases like PubMed to conduct our searches. We collected articles that were either Open Access or were accessible via our student affiliation with UCLA. For each article we selected, we sorted information into 15 unique columns: DOI/URL, Title, Author(s), Journal Name, Publication Year, Country, Keywords, Data Collected, Method(s), Data Deposited, DOI/URL of Data Deposited, Data Repository, DOI of Cited Data Paper, Funding Source, and Journal Data Availability Statements/Requirements. 

––––––––––––––––––––

Data Cleaning

As we collected our data, we refined and clarified our definitions for each of our categories. “Publication Year” had to be within the last five years, so we filtered for articles published between 2021 and 2026. “Country” was determined by the authors’ stated origin or the institution or organization they represented, whichever we could find based on the information the article and/or authors provided. Then, with every entry for the “Data Deposited” column, we used Federer, et al.’s terms for data availability (described in their article “Data Sharing in PLOS ONE: An Analysis Of Data Availability Statements”) to create a homogeneous labelling system for readability and consistency. When needed, we adapted Federer's system to better suit our data. For example, “None” was used if there was no data to input. For “Funding Statements,” if the authors declared they did not receive funding, we translated it into “None,” and  if a funding statement was missing from the article, we translated it into “Missing Statement.” Likewise for “Data Deposited?,", if all the relevant data was declared to be in the paper, we marked the DOI/URL of the Data Deposited as “None.” For the columns with multiple codes, refer to our Data Dictionary above for further explanation. 

Additional cleaning involved addressing small details to remove inconsistencies. This included replacing semicolons with commas, standardizing capitalization, and removing double spaces. Cleaning these details allowed us to create reliable charts using Python. Lastly, we reviewed each link to ensure all remained active after our initial data collection. Links that were dead or led to error pages were re-pasted or edited during the data cleaning period.

––––––––––––––––––––

Related Publications

Federer, L. M., Belter, C. W., Joubert, D. J., Livinski, A., Lu, Y.-L., Snyders, L. N., & Thompson, H. (2018). Data Sharing in PLOS ONE: An Analysis Of Data Availability Statements. PLOS ONE, 13(5), e0194768. https://doi.org/10.1371/journal.pone.0194768 

Moylan, Claire, and Eric Frawley. “Performance in Sports Psychology.” Data set. Zenodo, December 2026. https://doi.org/10.5281/zenodo.25110367. 

––––––––––––––––––––

Rights and Reuse

CC-BY 4.0
Creative Commons Attribution 4.0 International

This license requires that reusers give credit to the creator. It allows reusers to distribute, remix, adapt, and build upon the material in any medium or format, even for commercial purposes.

BY Credit must be given to Eric Frawley and Claire Moylan.

Rights URI
https://creativecommons.org/licenses/by/4.0/
