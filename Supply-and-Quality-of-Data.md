> This section will be rewritten based on information and guidance to be provided by DECDG.

> [Original content here](http://data.worldbank.org/about/open-government-data-toolkit/supply-of-data)

***

### Add to Outline ###

* Who is this section for?
* Overview: what does "quality" mean?
* Add descriptions for each kind of data

***

*LINDA TO EDIT*

This section provides guidance on the management and curation of data to ensure that they meet Open Data best practices, as well as the established standards of professional data communities. It is intended for individuals and organizations that are involved in the production of data, such as government ministries and statistical agencies, but data consumers who want to understand how public data are produced may also find this section informative.

# General Standards of Quality #

*LINDA TO EDIT: Keep in mind though that these definitions are verbatim or paraphrases of the original documents, and we probably shouldn't stray too much from them*

While "quality" can be an ambiguous concept, the understanding of what quality means in the realm of data has been well defined for some time. EuroStat's [definition of quality in statistics](http://epp.eurostat.ec.europa.eu/portal/page/portal/quality/documents/ess%20quality%20definition.pdf) provides a set of six quality dimensions that originally defined statistical data, but can also be applied to many other types of data:

* **Relevance:**  the degree to which statistics meet current and potential users’ needs.
* **Accuracy and Reliability:** the degree to which data are free of errors arising from various factors. In the context of statistics, accuracy means the closeness of the estimated value to that of the true (unknown) value in the population.
* **Timeliness and Punctuality:** how soon the data are published relative to what they measure, and how closely data updates adhere to the intended publication schedule.
* **Accessibility and Clarity:** the ease with which users can access the data and the degree to which they are explained through metadata.
* **Comparability:** the degree to which data can be compared across time, regions or other domains.
* **Coherence:** the degree to which data comport to recognized definitions and methodologies.

A similar set of dimensions, published in the [Project Open Data document](http://project-open-data.github.io/principles), can be used to understand quality, specifically in the context of Open Data:

* **Public:** government data are treated with a presumption that favors openness to the extent permitted by law and subject to privacy, confidentiality, security or other valid restrictions.
* **Accessible:** Open Data are made available in convenient, modifiable and open formats that can be retrieved, downloaded, indexed and searched.
* **Described:** Open Data are described fully so that consumers of the data have sufficient information to understand their strengths, weaknesses, analytical limitations and security requirements, as well as how to process them.
* **Reusable:** Open Data are made available under an open license that places no restrictions on their use.
* **Complete:** Open Data are published in primary forms (i.e., as collected at the source), with the finest possible level of granularity that is practicable and permitted by law and other requirements.
* **Timely:** Open Data are made available as quickly as necessary to preserve the value of the data.
* **Managed Post-Release:** A point of contact is designated to assist with data use and respond to complaints about adherence to these Open Data requirements.




# Data Standards #

While the principles of quality described in the previous paragraphs generally apply to all data types, the standards and details by which data are produced and evaluated vary according to the type of data in question. The following sections summarize the standards relevant to each data type.



## Statistics and National Accounts ##

*TIM TO REVISE*

National Accounts present the income, output and expenditure categories across an economy for various entities such as households, businesses and government. These statistics are generally produced and/or coordinated by National Statistics Offices (NSOs) in each country according to detailed standards and methodologies. 

* [United Nations List of Statistical Standards](http://unstats.un.org/unsd/iiss/List-of-Statistical-Standards.ashx) *-- a catalog of a) statistical classifications, b) definitions & concepts, and c) methodologies and procedures*
* [UK Guidlines for Measuring Statistical Quality](http://www.ons.gov.uk/ons/guide-method/method-quality/quality/guidelines-for-measuring-statistical-quality/index.html)
* [Quality of Statistical Output Checklist](http://www.cbs.nl/NR/rdonlyres/4119715F-7437-4379-9A70-90A0893F949E/0/2009ChecklistQualityofStatisticalOutput.pdf)
* [World Bank Statistical Capacity Indicator](http://go.worldbank.org/UI0WGV6KW0)
* IMF Guidance
  * [SDDS](http://dsbb.imf.org/Pages/SDDS/Overview.aspx)
  * [GDDS](http://dsbb.imf.org/Pages/GDDS/Home.aspx)
  * [DQAF](http://dsbb.imf.org/Pages/DQRS/DQAF.aspx)
  * [Reports on Observance of Standards & Codes](http://www.imf.org/external/NP/rosc/rosc.aspx) (ROSC) - summarize the extent to which countries observe certain internationally recognized standards and codes

## Contracts Data ##

*LINDA TO REVISE*

"Contracting" refers to the processes by which public institutions procure goods and services. Contracting data includes information on issued tenders or requests for proposals (RFPs), contracts awarded, performance evaluation and completion and more. To encourage best practices in disclosure in public contracting, the Open Contracting Partnership developed a [set of principles](http://www.open-contracting.org/global_principles), which can be adapted to specific sector and local contexts, and a [data standard](http://www.open-contracting.org/open_contracting_data_standards), which is a work in progress. The principles make contracting more competitive and fair, support global transparency and open government movements, and guide governments and stakeholders in data disclosure to enable understanding, effective monitoring, efficient performance and accountability for outcomes. The data standard will offer tools and services to improve access to connected -- not disjointed -- contracting data.


## Budget Data ##

*LINDA TO REVISE*

Budget data refer to public sector spending, disaggregated by level of government, functional or programmatic category, fiscal year and source of finance.

* [BOOST](http://wbi.worldbank.org/boost/boost-initiative) -- a comprehensive public spending database established in 57 countries, the BOOST initiative is a Bank-wide collaborative effort to facilitate access to budget data and improve decision-making processes and transparency. The BOOST platform uses government data and a 26-digit template to make highly granular fiscal data easier to understand and accessible to key users such as legislatures and civil society. Expenditure data are distributed on core fiscal dimensions, such as function, economic and fund sources, and can be linked with additional datasets to support broader efficiency and equity analyses. BOOST is also used for building open budgets, by making budget data accessible to key users in a consistent and readily understood framework, which helps enhance accountability.

* <http://community.openspending.org> -  OpenSpending is a central, high-quality, open database comprised of public financial information, including budgets, spending and balance sheets; a community of users and contributors to this database; and a set of open resources providing technical, fiscal and political understanding necessary to work with financial information. OpenSpending tracks and analyzes public financial information globally, and its database is a resource for journalists, academics, campaigners and others to discuss and investigate public financial information.


## Transport Data ##

*LINDA TO REVISE*

Transport data may refer to high-level infrastructure, usage and capacity (extent of roads, number of vehicles in a population, fuel consumption). However, in this context transport data more often refers to data about public or mass transit, such as the availability of trains, buses, taxis and schedules.

[General Transit Feed Specification](https://developers.google.com/transit/gtfs) (GTFS) defines a common format for public transportation schedules and associated geographic information. This allows users or developers to build apps such as <http://thetransitapp.com>

GTFS is common format for public transportation schedules and associated geographic information. GTFS "feeds" allow public transit agencies to publish transt data and developers to write applications in an interoperable way.

A GTFS feed is composed of a series of text files collected in a ZIP file. Each file models a particular aspect of transit information: stops, routes, trips, and other schedule data. The details of each file are defined in the GTFS reference. An example feed can be found in the GTFS examples. A transit agency can produce a GTFS feed to share their public transit information with developers, who write tools that consume GTFS feeds to incorporate public transit information into their applications. GTFS can be used to power trip planners, time table publishers, and a variety of applications, too diverse to list here, that use public transit information in some way.

# Geospatial Data #

*TIM TO REVISE*

Geospatial data identifies the geographic aspects of things, such as the location of buildings or polling locations, boundaries of neighborhoods and cities, or the location of forest concessions to name a very few.

## Microdata ##

*LINDA TO REVISE - Let me know if it's too opaque*

Microdata refer survey responses from individuals, households or businesses, one application of which is to produce aggregate statistics. Because there is an implicit (and often legal) expectation of confidentiality, microdata are subject to especially high standards concerning their distribution, and almost always undergo techniques to [anonymize the data](#anonymization).

* [World Bank Microdata Practices & Tools](http://microdata.worldbank.org/index.php/practices-and-tools) *-- Methodologies for microdata*

Practices and tools
Operating the Microdata Library involves the acquisition, preparation, documentation, cataloging, dissemination and preservation of datasets and their associated material describing how the data were collected and compiled - the metadata. For all these tasks, we follow agreed international standards and good practices.

Initially, preparing datasets for inclusion in the Microdata Library has focused on datasets managed or held by the World Bank and a few other agencies where the preparation, documentation and cataloging have been carried out in accordance with the Data Documentation Initiative (DDI) standard. The World Bank datasets consist of household surveys - carried out for specific operations, for example, to complete an impact evaluation, evaluate the impact, research studies, and surveys carried out as part of the living standard measurement study (LSMS) - and other surveys carried out as part of global programs to assess the impact of migration and to monitor the investment climate.

The policy in developing the Library has been to only include those data sets where complete metadata are available and where access to data sets can also be provided. Procedures for getting access to the data are set out in the Terms of Use. For those data sets held and managed by the World Bank, open access will be provided as far as possible in line with the open data initiative. For other datasets, where the Bank does not have ownership of the data, the procedures for obtaining access and the conditions of use are determined by the owner.

The Library will continue to acquire new data sets for inclusion as they become available and as other agencies are prepared to publish metadata in the catalog.

Future acquisitions will focus on the backlog of datasets held and managed by the World Bank and discussions will be held with other dataset owners to identify material that will be suitable for inclusion. It is expected that new acquisitions will be added to the Library on a regular basis.

## Aid Data ##

*LINDA TO REVISE*

Aid Data refer to the resources and activities through which institutions finance international development.

* [IATI](http://www.aidtransparency.net/)

Developing countries face huge challenges in accessing up-to-date information about aid, development and humanitarian flows – information that they need to plan and manage those resources effectively. Similarly, citizens in developing countries and in donor countries lack the information they need to hold their governments to account for the use of those resources. IATI aims to address these challenges by making information about aid spending easier to access, use and understand.

IATI is a voluntary, multi-stakeholder initiative that seeks to improve the transparency of aid, development and humanitarian resources in order to increase their effectiveness in tackling poverty. IATI brings together donor and recipient countries, civil society organisations and other experts in aid information who share the aspirations of the original IATI Accra Statement and are committed to working together to increase the transparency of aid.


# More Guidance on Quality and Techniques #

## Data Governance ##

*TIM TO REVISE*

* [Data Portal Quick-Setup Guides by data.gov.uk](http://data.gov.uk/category/tags/open-data-portal) *-- pertains generally to how datasets are managed and administered within a portal*


## Anonymization ##

*TIM TO REVISE*

* [Manual for statistical disclosure control (data anonymization) for
  microdata](http://neon.vb.cbs.nl/casc/Handbook.htm) *-- anonymization of statistics*
* [Software plus manual for data anonimization of table data](http://neon.vb.cbs.nl/casc/tau.htm) *-- looks like it duplicates the previous bullet*
* [Anonymization Guide from the UK's Information Commissioner's
  Office](http://www.ico.gov.uk/for_organisations/data_protection/topic_guides/anonymisation.aspx) *-- anonymization of data generally (not just statistics)*
* [World Economic Forum study 'Rethinking Personal Data: Strengthening
  Trust'](http://www3.weforum.org/docs/WEF_IT_RethinkingPersonalData_Report_2012.pdf)

## Metadata ##

*TIM TO REVISE*

* [Data Documentation Initiative](http://www.ddialliance.org/)
* [Dublin Core](http://dublincore.org/) and [DCAT](http://www.w3.org/TR/vocab-dcat/)
* See also: [metadata standards](http://en.wikipedia.org/wiki/Metadata_standards)

***



# Parking Lot #

* How to select data (which fruits are low-hanging)? *--perhaps put this in the ODRA section?*
  * Link to country pages from WDI, UN, etc

