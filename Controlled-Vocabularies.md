## Table of Contents
<!-- MarkdownTOC -->
1. [List of Darwin Core terms that recommend the use of controlled vocabularies](#ListDwCtermsRecommendCV)
2. [Available Controlled Vocabularies](#AvailableCVs)
3. [Consequences of not using Controlled Vocabularies](#MessCVsInAggregators)
<!-- /MarkdownTOC -->

<a name="ListDwCtermsRecommendCV"></a>
## List of Darwin Core terms that recommend the use of controlled vocabularies

**Following is the list of Darwin Core terms that have recommendations to follow a controlled vocabulary.**

Please note that some of the terms are associated with / linked to recommended resources (for example, ISO codes). For  other terms, there are no exhaustive, comprehensive controlled vocabularies available. However, several efforts have been done to build controlled vocabularies. 
We, the community, have started the process of gathering those scattered sources (see below).

### Darwin Core terms that are recommended to use controlled vocabularies:
<table>
  <tr>
    <th align="left"><b>Class</b></th>
    <th align="left"><b>Term</b></th>
    <th align="left"><b>Recommended</b></th>
  </tr>
  <tr>
    <td rowspan="3"><i><b>Record-level</b></i></td>
    <td>dcterms:type</td>
    <td>
      <a href="http://dublincore.org/documents/dcmi-type-vocabulary/#H7">
       DCMI Type Vocabulary
      </a>
     </td>
  </tr>
  <tr>
    <td>dcterms:language</td>
    <td>RFC 4646</td>
  </tr>
  <tr>
    <td>basisOfRecord</td>
    <td>
      <a href="http://rs.tdwg.org/dwc/terms/index.htm">
       Darwin Core classes
      </a>
     </td>
  </tr>
  <tr>
    <td rowspan="7"><i><b>Occurrence</b></i></td>
    <td>sex</td>
    <td></td>
  </tr>
  <tr>
    <td>lifeStage</td>
    <td></td>
  </tr>
  <tr>
    <td>reproductiveCondition</td>
    <td></td>
  </tr>
  <tr>
    <td>behavior</td>
    <td></td>
  </tr>
  <tr>
    <td>establishmentMeans</td>
    <td></td>
  </tr>
  <tr>
    <td>occurrenceStatus</td>
    <td></td>
  </tr>
  <tr>
    <td>disposition</td>
    <td></td>
  </tr>
  <tr>
    <td><i><b>Organism</b></i></td>
    <td>organismScope</td>
    <td></td>
  </tr>
  <tr>
    <td><i><b>Event</b></i></td>
    <td>sampleSizeUnit</td>
    <td>
       <a href="http://www.wurvoc.org/vocabularies/om-1.8/">
       Ontology of Units of Measure
       </a>
      </td>
  </tr>
  <tr>
    <td rowspan="11"><i><b>Location</b></i></td>
    <td>higherGeographyID</td>
    <td>
      <a href="http://www.getty.edu/research/tools/vocabularies/tgn/">
       Getty Thesaurus of Geographic Names
       </a>
    </td>
  </tr>
  <tr>
    <td>continent</td>
    <td>
      <a href="http://www.getty.edu/research/tools/vocabularies/tgn/">
       Getty Thesaurus of Geographic Names
       </a>
    </td>
  </tr>
  <tr>
    <td>waterbody</td>
    <td>
      <a href="http://www.getty.edu/research/tools/vocabularies/tgn/">
       Getty Thesaurus of Geographic Names
       </a>
    </td>
  </tr>
  <tr>
    <td>islandGroup</td>
    <td>
      <a href="http://www.getty.edu/research/tools/vocabularies/tgn/">
       Getty Thesaurus of Geographic Names
       </a>
    </td>
  </tr>
  <tr>
    <td>island</td>
    <td>
      <a href="http://www.getty.edu/research/tools/vocabularies/tgn/">
       Getty Thesaurus of Geographic Names
       </a>
    </td>
  </tr>
  <tr>
    <td>country</td>
    <td>
      <a href="http://www.getty.edu/research/tools/vocabularies/tgn/">
       Getty Thesaurus of Geographic Names
       </a>
    </td>
  </tr>
  <tr>
    <td>countryCode</td>
    <td>
      <a href="https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2">
       ISO 3166-1-alpha-2
       </a>
     </td>
  </tr>
  <tr>
    <td>geodeticDatum</td>
    <td>
      <a href="https://www.epsg-registry.org/">
       EPSG
       </a>
    </td>
  </tr>
  <tr>
    <td>verbatimCoordinateSystem</td>
    <td></td>
  </tr>
  <tr>
    <td>verbatimSRS</td>
    <td>
      <a href="https://www.epsg-registry.org/">
       EPSG
       </a>
    </td>
  </tr>
  <tr>
    <td>georeferenceVerificationStatus</td>
    <td>{'requires verification', 'verified by collector', or 'verified by curator' }</td>
  </tr>
  <tr>
    <td><i><b>Identification</b></i></td>
    <td>identificationVerificationStatus</td>
    <td>HISPID/ABCD</td>
  </tr>
  <tr>
    <td rowspan="3"><i><b>Taxon</b></i></td>
    <td>taxonRank</td>
    <td></td>
  </tr>
  <tr>
    <td>nomenclaturalCode</td>
    <td></td>
  </tr>
  <tr>
    <td>taxonomicStatus</td>
    <td></td>
  </tr>
  <tr>
    <td rowspan="2"><i><b>MeasurementOrFact</b></i></td>
    <td>measurementType</td>
    <td></td>
  </tr>
  <tr>
    <td>measurementUnit</td>
    <td>
      <a href="https://en.wikipedia.org/wiki/International_System_of_Units#Base_units">
       International System of Units (SI)
       </a>
     </td>
  </tr>
  <tr>
    <td><i><b>ResourceRelationship</b></i></td>
    <td>relationshipOfResource</td>
    <td></td>
  </tr>
</table>

### **Other Darwin Core fields that have inherent restrictions on values are:**

<table>
  <tr>
    <th align="left"><b>Class</b></th>
    <th align="left"><b>Term</b></th>
    <th align="left"><b>Restriction</b></th>
  </tr>
<tr>
    <td><i><b>Record-level</b></i></td>
    <td>dcterms:modified</td>
    <td>
      <a href="https://en.wikipedia.org/wiki/ISO_8601#Dates">
       ISO 8601:2004(E)</a> <= now
     </td>
  </tr>
  <tr>
    <td><i><b>Occurrence</b></i></td>
    <td>individualCount</td>
    <td>positive integer or 0</td>
  </tr>
<tr>
    <td rowspan="7"><i><b>Event</b></i></td>
    <td>eventDate</td>
    <td>
      <a href="https://en.wikipedia.org/wiki/ISO_8601#Dates">
       ISO 8601:2004(E)</a> <= now
     </td>
  </tr>
<tr>
    <td>eventTime</td>
    <td>
      <a href="https://en.wikipedia.org/wiki/ISO_8601#Times">
       ISO 8601:2004(E)</a> <= now
     </td>
  </tr>
<tr>
    <td>startDayOfYear</td>
    <td>positive integer <= 366 (or 365)</td>
  </tr>
<tr>
    <td>endDayOfYear</td>
    <td>positive integer <= 366 (or 365)</td>
  </tr>
<tr>
    <td>year</td>
    <td>integer <= current year</td>
  </tr>
<tr>
    <td>month</td>
    <td>positive integer <= 12</td>
  </tr>
<tr>
    <td>day</td>
    <td>positive integer <= 31 (or 30, or 28)</td>
  </tr>
<tr>
    <td rowspan="9"><i><b>Location</b></i></td>
    <td>decimalLatitude</td>
    <td>real number between -90 and 90 inclusive</td>
  </tr>
<tr>
    <td>decimalLongitude</td>
    <td>real number between -180 and 180 inclusive</td>
  </tr>
<tr>
    <td>coordinateUncertaintyInMeters</td>
    <td>real number > 0</td>
  </tr>
<tr>
    <td>coordinatePrecision</td>
    <td>subset of positive real numbers> 0</td>
  </tr>
<tr>
    <td>pointRadiusSpatialFit</td>
    <td>0 or positive real number >= 1</td>
  </tr>
<tr>
    <td>footprintWKT</td>
    <td>valid geometry in Well-known Text</td>
  </tr>
<tr>
    <td>footprintSRS</td>
    <td>valid SRS in Well-known Text</td>
  </tr>
<tr>
    <td>footprintSpatialFit</td>
    <td>0 or positive real number >= 1</td>
  </tr>
<tr>
    <td>georeferencedDate</td>
    <td>
      <a href="https://en.wikipedia.org/wiki/ISO_8601#Dates">
       ISO 8601:2004(E)</a> <= now
     </td>
  </tr>
<tr>
    <td><i><b>Identification</b></i></td>
    <td>dateIdentified</td>
    <td>
      <a href="https://en.wikipedia.org/wiki/ISO_8601#Dates">
       ISO 8601:2004(E)</a> <= now
     </td>
  </tr>
<tr>
    <td><i><b>Taxon</b></i></td>
    <td>namePublishedInYear</td>
    <td>four-digit year</td>
  </tr>
<tr>
    <td><i><b>MeasurementOrFact</b></i></td>
    <td>measurementDeterminedDate</td>
    <td>
      <a href="https://en.wikipedia.org/wiki/ISO_8601#Dates">
       ISO 8601:2004(E)</a> <= now
     </td>
  </tr>
<tr>
    <td><i><b>ResourceRelationship</b></i></td>
    <td>relationshipEstablishedDate</td>
    <td>
      <a href="https://en.wikipedia.org/wiki/ISO_8601#Dates">
       ISO 8601:2004(E) </a> <= now
     </td>
  </tr>
</table>

<a name="AvailableCVs"></a>
## Available Controlled Vocabularies
So far, you can find a **_preliminary compilation of controlled vocabularies_** in this file: [ControlledVocabs Resources](https://tinyurl.com/k7uwmwx). 

That file is open for everyone to comment on, and we invite you to do so!

If you have a controlled vocabulary for any term in Darwin Core that recommends the use of a controlled vocabulary (see table below), please consider sharing it. To do so, you can:

a) post an issue in this GitHub repository.

b) send your message via the [Darwin Core Hour Input Form](https://tinyurl.com/zja2muz). Don't forget to provide your email address so that we can get in contact.

<a name="MessCVsInAggregators"></a>
## Consequences of not using Controlled Vocabularies
The lack of adherence to controlled vocabularies cause the data to be highly heterogeneous, and therefore very difficult to find and use.
We have compiled the actual values found in fields that recommend the use of controlled vocabularies from GBIF, VertNet and iDigBio, as a way to expose how messy data are and how difficult it is to deal with these data.
You can take a look at those values [HERE](https://github.com/tdwg/dwc-qa/tree/master/data).