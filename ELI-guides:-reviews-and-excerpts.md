## A technical implementation guide (2nd edition)

Source: https://publications.europa.eu/en/publication-detail/-/publication/8159b75d-5efc-11e8-ab9c-01aa75ed71a1

ELI URIs can identify paragraphs, articles and sections. See "2.2.3.  How do I create ELIs for subdivisions (articles and paragraphs)?"

Examples:
* /eli/law/2015/123/article/3/paragraph/2 (sub-URI "/eli/law/2015/123/article" is incomplete)
* /eli/law/2015/123/article_3/paragraph_2 (prefered because all sub-URIs are complete)

3.1.4. What is the ELI ontology not?:

A document model to describe the structure of the legal documents themselves. ELI captures only the metadata of the documents.

3.1.7. How do I transition from ELI 1.0 to ELI 1.1?:
* use eli:LegalResourceSubdivision instead of eli:LegalResource to type the subcomponents of an act (articles, paragraphs, sections, etc.)
* use eli:number instead of eli:id_local to indicate the number of a resource or article

4.1.6.  What is the recommended way to describe a subdivision of a legal act in ELI, like a section or article?
* Give an ELI URI to each of the subdivision you need to identify.
* Use the class eli:LegalResourceSubdivision as the type of resource.
* Optionally, use eli:number to describe the number of the section or the article.
* Use eli:is_part_of to link the subdivision to the whole act URI and/or to its parent subdivision in the text.
* Since eli:LegalResourceSubdivision is a subclass of eli:LegalResource, you can use any other ELI metadata to further refine the description of the subdivision (indicate relevant area, date of entry into force for the article, etc.).

## The European legislation identifier : good practices and guidelines

https://publications.europa.eu/en/publication-detail/-/publication/514875b4-5efd-11e8-ab9c-01aa75ed71a1

Mostly about organisational topics and a list of detailed good technical practices.