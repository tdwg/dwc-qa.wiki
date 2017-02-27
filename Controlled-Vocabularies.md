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

<table>
  <tr>
    <th align="left"><b>Class</b></th>
    <th align="left"><b>Term</b></th>
    <th align="left"><b>Restriction</b></th>
  </tr>
<tr>
    <td><i><b>Record-level</b></i></td>
    <td>dcterms:modified</td>
    <td>SO 8601:2004(E) <= now</td>
  </tr>
  <tr>
    <td><i><b>Occurrence</b></i></td>
    <td>individualCount</td>
    <td>positive integer or 0</td>
  </tr>
<tr>
    <td rowspan="7"><i><b>Event</b></i></td>
    <td>eventDate</td>
    <td>ISO 8601:2004(E) <= now</td>
  </tr>
<tr>
    <td>eventTime</td>
    <td>ISO 8601:2004(E)</td>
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
    <td>ISO 8601:2004(E) <= now</td>
  </tr>
<tr>
    <td><i><b>Identification</b></i></td>
    <td>dateIdentified</td>
    <td>ISO 8601:2004(E) <= now</td>
  </tr>
<tr>
    <td><i><b>Taxon</b></i></td>
    <td>namePublishedInYear</td>
    <td>four-digit year</td>
  </tr>
<tr>
    <td><i><b>MeasurementOrFact</b></i></td>
    <td>measurementDeterminedDate</td>
    <td>ISO 8601:2004(E) <= now</td>
  </tr>
<tr>
    <td><i><b>ResourceRelationship</b></i></td>
    <td>relationshipEstablishedDate</td>
    <td>ISO 8601:2004(E) <= now</td>
  </tr>
</table>
