## ELI
* [ELI Open Data](http://data.europa.eu/euodp/en/data/dataset?groups=eli)

## dokieli (https://dokie.li/)
> is a clientside editor for decentralised article publishing, annotations and social interactions

Great software, but not intended for PDF files.

## hypothes.is
* [hypothes.is](https://hypothes.is)
* [Installation](https://h.readthedocs.io/en/latest/developing/install/) - requires PostgreSQL, Elasticsearch with ICU Analysis plugin, RabbitMQ
* [A simple PHP wrapper for the Hypothes.is REST API](https://github.com/asmecher/HypothesisPHP) - also for creating annotations
* [scibot](https://github.com/SciCrunch/scibot)
* [Fuzzy Anchoring](https://web.hypothes.is/blog/fuzzy-anchoring/)
* [Hypoth.is documentation](https://h.readthedocs.io/en/latest/)

## hypothis.is PDF viewer
* [PDF.js + Hypothes.is on your site](https://github.com/hypothesis/pdf.js-hypothes.is)
* https://github.com/hypothesis/pdf.js-hypothes.is/blob/master/viewer/web/viewer.js - „extractPageText“, ...

## hypoth.is API
* [API specifikation](https://hypothes.is/api/)
* [Python scripts for interacting with the hypothes.is API.](https://github.com/kshaffer/pypothesis) - from 2016. Only for reading annotations.

### hypoth.is API authorisation
* https://h.readthedocs.io/en/latest/api/authorization/
* https://h.readthedocs.io/en/latest/api/using-oauth/ - Oauth not needed for single user
* https://h.readthedocs.io/en/latest/publishers/authorization-grant-tokens/ - includes Python source code using „jwt.encode“ from PyJWT

## Standards
* [Web Annotation Data Model](https://www.w3.org/TR/annotation-model/) - W3C Recommendation 23 February 2017
* [OParl](https://oparl.org) - relevant, but not really a Standard, does not completely conform to Linked Data requirements

## Platforms with documents
* www.politik-bei-uns.de - Open Source
* www.meine-stadt-transparent.org - Open Source
* [Ratsinformationssystem der Stadt Köln](https://ratsinformation.stadt-koeln.de)

## auto-linkers
* https://openjur.de - mentions API but empty documentation pages!
* https://dejure.org/vernetzung.html
* https://lexetius.com - uses dejure.org only for decisions, not for norms