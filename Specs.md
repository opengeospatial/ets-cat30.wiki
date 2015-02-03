## Specification issues

This page identifies possible issues (errors, ambiguities, etc.) in the relevant specifications that affect implementation or test development.

### OGC 12-176r5

#### 01. OpenSearch autodiscovery
The "[autodiscovery](http://www.opensearch.org/Specifications/OpenSearch/1.1#Autodiscovery)" facility in OpenSearch recommends inserting link elements into search results, but this is not what is addressed in 6.5.6.2. Instead, it inserts a link in the capabilities document using an ill-suited ows:Contraint element.
Better to just follow the OpenSearch spec here by adding an atom:link element as suggested:

```xml
<ExtendedCapabilities xmlns="http://www.opengis.net/ows/2.0" xmlns:atom="http://www.w3.org/2005/Atom">
  <atom:link rel="search"
    href="http://example.com/csw/opensearch" 
    type="application/opensearchdescription+xml" 
    title="CSW 3.0 service" />
</ExtendedCapabilities> 
```


