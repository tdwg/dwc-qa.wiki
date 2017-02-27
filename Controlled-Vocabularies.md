###**The definitive list of Darwin Core fields that have recommendations to follow a controlled vocabulary is:**

<table>
  <tr>
    <th align="left"><b>Class</b></th>
    <th align="left"><b>Term</b></th>
    <th align="left"><b>Recommended</b></th>
  </tr>
  <tr>
    <td rowspan="3"><i><b>Record-level</b></i></td>
    <td>dcterms:type</td>
    <td>DCMI Type Vocabulary</td>
  </tr>
  <tr>
    <td>dcterms:language</td>
    <td>RFC 4646</td>
  </tr>
  <tr>
    <td>basisOfRecord</td>
    <td>Darwin Core classes</td>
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
    <td>Ontology of Units of Measure</td>
  </tr>
  <tr>
    <td rowspan="11"><i><b>Location</b></i></td>
    <td>higherGeographyID</td>
    <td>Getty Thesaurus of Geographic Names</td>
  </tr>
  <tr>
    <td>continent</td>
    <td>Getty Thesaurus of Geographic Names</td>
  </tr>
  <tr>
    <td>waterbody</td>
    <td>Getty Thesaurus of Geographic Names</td>
  </tr>
  <tr>
    <td>islandGroup</td>
    <td>Getty Thesaurus of Geographic Names</td>
  </tr>
  <tr>
    <td>island</td>
    <td>Getty Thesaurus of Geographic Names</td>
  </tr>
  <tr>
    <td>country</td>
    <td>Getty Thesaurus of Geographic Names</td>
  </tr>
  <tr>
    <td>countryCode</td>
    <td>ISO 3166-1-alpha-2</td>
  </tr>
  <tr>
    <td>geodeticDatum</td>
    <td>EPSG</td>
  </tr>
  <tr>
    <td>verbatimCoordinateSystem</td>
    <td></td>
  </tr>
  <tr>
    <td>verbatimSRS</td>
    <td>EPSG</td>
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
    <td>International System of Units (SI)</td>
  </tr>
  <tr>
    <td><i><b>ResourceRelationship</b></i></td>
    <td>relationshipOfResource</td>
    <td></td>
  </tr>
</table>

###**Other Darwin Core fields that have inherent restrictions on values are:**

| **TERM** | **RESTRICTION** |
| :-- | :---------- |
| dcterms:modified | ISO 8601:2004(E) <= now |
| individualCount | positive integer or 0 |
| eventDate | ISO 8601:2004(E) <= now |
| eventTime | ISO 8601:2004(E) |
| startDayOfYear | positive integer <= 366 (or 365) |
| endDayOfYear | positive integer <= 366 (or 365) |
| year | integer <= current year |
| month | positive integer <= 12 |
| day | positive integer <= 31 (or 30, or 28) |
| decimalLatitude | real number between -90 and 90 inclusive |
| decimalLongitude | real number between -180 and 180 inclusive |
| coordinateUncertaintyInMeters | real number > 0 |
| coordinatePrecision | subset of positive real numbers |
| pointRadiusSpatialFit | 0 or positive real number >= 1 |
| footprintWKT | valid geometry in Well-known Text |
| footprintSRS | valid SRS in Well-known Text |
| footprintSpatialFit | 0 or positive real number >= 1 |
| georeferencedDate | ISO 8601:2004(E) <= now |
| dateIdentified | ISO 8601:2004(E) <= now |
| namePublishedInYear | four-digit year |
| measurementDeterminedDate | ISO 8601:2004(E) <= now |
| relationshipEstablishedDate | ISO 8601:2004(E) <= now |
