The Re3gistry software is a reusable open-source solution for managing and sharing 'reference codes' through the use of persistent URIs, ensuring concepts are correctly referenced in any knowledge domain and/or by any software application. Licensed under the EUPL, it has been developed in a context-neutral way as an open-source project to be deployed or further evolved by anyone regardless of their field of knowledge.

This year we are participating in the Google Summer of Code Program, and we propose the following project idea. Please read it through and get in touch with us by posting in the following [GitHub discussion](https://github.com/ec-jrc/re3gistry/discussions/251).


## Graphic improvements: alternative visualisations to the reference code lists and interactive control dashboard 

### Description

The project requires enhancing the graphical representations of several elements: 

1) Providing alternative visualisations to the current "table view" or "hierarchical view". 
Extend a generic visualisation solution, analysing different options to see what would be the most suitable to navigate through the registry records and implement it. Some of these options could be: 

* alphabetical, cards or tiles, as used in https://agrovoc.fao.org/browse/agrovoc/en/index  

* graphs (dendrograms, tree views, or any other suitable representation)  

The visualisations should be responsive and as web-accessible as possible. The student should also develop a way to integrate them within the website through, for example, toggles, buttons, options, etc...The visualisations should be integrated into the source code so that they can be easily enabled-disabled.

2) Developing an interactive dashboard for the re3gistry manager and authorised users. The dashboard should be part of the admin space and should help to know at a glance some statistics of the different aspects handled by the re3gistry.

We expect simple and composed counters representing, among others: number of registers available, items by the register, items by status (valid, retired...), number of proposals (not yet public), languages in use (available-missing translations), number of users and available groups.

Counters should allow drilling down to specific details.  

The dashboard should be able to export customised PDF reports.

### The expected outcomes are:
- code and libraries used containing the improvements object of the call to be shared in the form of "GitHub project" hosted in the [GitHub Re3gistry repository](https://github.com/ec-jrc/re3gistry/projects?type=beta);
- [documentation](https://github.com/ec-jrc/re3gistry/tree/master/documentation) on the new features for users, administrators and developers through pull requests.

### Requirements
JAVA, EclipseLink, HTML 5, jQuery, Bootstrap, D3.js, Apache Tomcat, Apache Shiro, Apache SOLR, PostgreSQL, Docker

### Project length
175 hours 

### Mentors
Oriol Ruscalleda (oruscalleda@bilbomatica.es) and Unai Barrigon (ubarrigon@bilbomatica.es).

The activity is supported by the European Commission Joint Research Centre (Contacts: Jordi Escriu and Lorena Hernandez).

### Rating
Medium 
 
### Test of skills
1. Install the software following the steps from GitHub.
2. After that, go the "registry manager dashboard" and add a new tab named "Reports" - right after the "Data export" tab.
3. Once created, insert a sample d3 data visualisation from https://observablehq.com/@d3/gallery.
4. Make a screenshot of the updated management interface. 

### More info

About: https://joinup.ec.europa.eu/collection/are3na/solution/re3gistry/about  

GitHub’s space:  https://github.com/ec-jrc/re3gistry 

OSGeo Live: https://live.osgeo.org/en/overview/re3gistry_overview.html

Quick start OSGeo Live: https://live.osgeo.org/en/quickstart/re3gistry_quickstart.html
