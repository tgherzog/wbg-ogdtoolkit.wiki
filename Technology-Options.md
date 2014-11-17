> This section will be rewritten based on information and guidance to
> be provided by DECDG. Here is a [concept note](http://drive.google.com/open?id=1l1M_OGcw6JvhdizwMEoSaLyGz2-E3V3Onfib5uWLsJA).

> [Original content here](http://data.worldbank.org/about/open-government-data-toolkit/it-solutions)

---

This section provides guidance on the selection and implementation of various technologies used to develop Open Data platforms, with a particular focus on Open Data catalogs, which are the web-based systems used to make data available to end users. It is intended for IT specialists who play a lead or coordinating role in managing the technical infrastructure of an Open Data initiative.

# What does an Open Data Platform Look Like? #

>Summary of key technology considerations in OD platform design. I suggest building from the list developed in the Whythawk report, and including abbreviated summaries from that same report (some of the white paper discussion can fit here as well):

* Metadata: Descriptive and Structural
* Machine readable data access
* User accessibility (no registration)
* Data licensing: transparent, obvious, support for CC, ODL and other standards
* Clear source attribution
* Robust search (free text, faceting)
* API support
* Persistent data URI’s
* Federation and harvesting
* User experience (easy to use)
* Standards compliance
* Information security, performance and redundancy (not currently nt he Whythawk report)
* User feedback and engagement (not currently in the Whythawk report)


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

[DKAN](http://nucivic.com/dkan](http://nucivic.com/dkan) is designed to be "feature compatible" with CKAN; that is, its
underlying API is identical (i.e., systems designed to be compatible
with CKAN's API should work equally well with DKAN). DKAN is also
open-source, but is based on Drupal, a popular content management system
written in PHP instead of Python. This may be more appealing to
organizations that have already invested in Drupal-based websites.
Drupal has its own modular architecture with thousands of modules
available for download (custom modules are also possible), and a large
developer community.

**Examples**

* [Cologne (Germany)](http://www.offenedaten-koeln.de/)

## Junar ##

[Junar](http://www.junar.com) is a cloud-based SaaS open data platform, so data is typically managed within Junar’s infrastructure (the “all-in-one” model). Junar can either provide a complete data catalog or can provide data via an API to a separate user catalog.

*Examples*

* [Lima (Peru)](http://lima.datosabiertos.pe)
* [Chile](http://recursos.datos.gob.cl)
* [Costa Rica](http://datosabiertos.gob.go.cr)

## Open Data Soft ##

*Add from Platforms paper*

## Semantic Media Wiki ##

*Add from Platforms paper*

## Socrata ##

[Socrata](http://www.socrata.com) is a cloud-based SaaS open data
catalog platform that provides API, catalog, and data manipulation
tools. One distinguishing feature of Socrata is that it allows users to
create views and visualizations based on published data and save those
for others to use. Additionally, Socrata offers an open source version
of their API, intended to facilitate transitions for customers that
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

* Platforms white paper *Do we want to release this publicly?*
* [Whythawk report](#LINK)
* <https://checklists.opquast.com/en/opendata>
* [ODI Presentation: How to choose the right open data platform for you](http://www.scribd.com/doc/246134303/How-to-choose-the-right-open-data-platform-for-you)