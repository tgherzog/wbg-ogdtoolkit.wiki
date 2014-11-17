> This section will be rewritten based on information and guidance to
> be provided by DECDG. Here is a [concept note](http://drive.google.com/open?id=1l1M_OGcw6JvhdizwMEoSaLyGz2-E3V3Onfib5uWLsJA).

> [Original content here](http://data.worldbank.org/about/open-government-data-toolkit/it-solutions)

---

This section provides guidance on the selection and implementation of various technologies used to develop Open Data platforms, with a particular focus on Open Data catalogs, which are the web-based systems used to make data available to end users. It is intended for IT specialists who play a lead or coordinating role in managing the technical infrastructure of an Open Data initiative.

# What does an Open Data Platform Look Like? #

An Open Data platform provides an online "front door" for end users to access the data and resources available under an Open Data initiative. Typically, an Open Data platform is a synthesis of different products and services, such as a data catalog (that provides easy access to available datasets), an online forum (questions, technical support and feedback), a knowledge base (background and training materials), a blog (communications and outreach) or an events calendar. These services are often delivered via different products designed for specific purposes and inter-operability, as opposed to a single product that does everything.

The centerpiece of an Open Data platform is typically data catalog. As described below, data catalogs can be relatively simple and "stand alone" or they can be very sophisticated, an integrated with other systems. However, all open data catalogs share a few common characteristics (more extensive lists of characteristics are [also available](https://checklists.opquast.com/en/opendata)):

* **Easy user access.** Typically have no registration

* **Search**. Faceted, SEO friendly

* **Machine readable data access**. 

* **Metadata**. including source attribution, most recent date

* **Clear data licenses**. transparent, obvious, support for CC, ODL and other standards

* **Data Visualization/Preview**. 

* **Standards compliance**. Data formats, metadata, persistent URLs

* **Application Programming Interface**. (can talk about harvesting here too)


# Four Models of an Open Data Platform #

Integrate [this interactive graphic](http://tim.zognet.net/wb/it/index.html)

# Commonly Used Open Data Platforms #

## CKAN ##

[CKAN](http://ckan.org/) is an open-source data catalog formally supported by the Open
Knowledge Foundation ([http://okfn.org](http://okfn.org/)).  CKAN can be installed
on any Linux server, including cloud-hosted configurations. The Open
Knowledge Foundation also offers hosting services for a monthly
fee.  CKAN is written in the Python programming language, and is
designed for publishing and managing data either through a user
interface or through an API. CKAN has a modular architecture through
which additional or custom features may be added.

**Examples**

* [Edo (Nigeria)](http://data.edostate.gov.ng/)
* [Brazil](http://dados.gov.br/)
* [United States](http://catalog.data.gov/)
* [Africa Open Data](http://africaopendata.org/)

## DKAN ##

[DKAN](http://nucivic.com/dkan](http://nucivic.com/dkan) is designed to be "feature compatible" with CKAN. This means that its
underlying API is identical, so systems designed to be compatible
with CKAN's API should work equally well with DKAN. DKAN is also
open source, but it is based on Drupal, a popular content management system
written in PHP instead of Python. This may be more appealing to
organizations that have already invested in Drupal-based websites.
Drupal has its own modular architecture with thousands of modules
available for download, as well as an option to customize modules, and a large
developer community.

**Examples**

* [Cologne (Germany)](http://www.offenedaten-koeln.de/)

## Junar ##

[Junar](http://www.junar.com) is a cloud-based SaaS Open Data platform, so data is typically managed within Junar’s infrastructure (the “all-in-one” model). Junar can provide either a complete data catalog or data via an API to a separate user catalog.

*Examples*

* [Lima (Peru)](http://lima.datosabiertos.pe)
* [Chile](http://recursos.datos.gob.cl)
* [Costa Rica](http://datosabiertos.gob.go.cr)

## Open Data Soft ##

*Add from Platforms paper*

## Semantic Media Wiki ##

*Add from Platforms paper*

## Socrata ##

[Socrata](http://www.socrata.com) is a cloud-based SaaS Open Data
catalog platform that provides API, catalog and data manipulation
tools. One distinguishing feature of Socrata is that it allows users to
create views and visualizations based on published data and save them
for others to use. Additionally, Socrata offers an open-source version
of its API, intended to facilitate transitions for customers that
decide to migrate away from the SaaS model.

*Examples*

* [Chicago (U.S.)](https://data.cityofchicago.org)
* [San Francisco (U.S.)](https://data.sfgov.org)
* [Kenya](https://opendata.go.ke)
* [UNDP](https://data.undp.org)


## Swirrl ##

*Add from platforms paper*



# Additional Resources #

*Need summary annotations*

* [Technology Options for Open Government Data Platforms](../docs/OGDPlatforms-White-Paper.docx) (World Bank, January, 2014). This white paper discusses characteristics of several different products and services provided by different organizations.

* [Technical Assessment of Open Data Platforms for National Statistical Organisations](#LINK) (World Bank, October, 2014). This research report is intended to provide a better understanding and assessment of the technical issues related to data dissemination tools that NSOs use (or could use) to distribute data to the public under an open data initiative. 

* <https://checklists.opquast.com/en/opendata>

* [ODI Presentation: How to choose the right open data platform for you](http://www.scribd.com/doc/246134303/How-to-choose-the-right-open-data-platform-for-you)