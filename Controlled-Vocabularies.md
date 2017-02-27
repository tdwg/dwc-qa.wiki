###**The definitive list of Darwin Core fields that have recommendations to follow a controlled vocabulary is:**
Note that in bold are the Darwin Core classes to which the terms belong.

| _Record-level terms_ | _Recommended_ |
| :-- | :---------- |
| dcterms:type | DCMI Type Vocabulary |
| dcterms:language | RFC 4646 |
| basisOfRecord | Darwin Core classes |

| _Occurrence terms_ | _Recommended_ |
| :-- | :---------- |
| sex | |
| lifeStage | |
| reproductiveCondition | |
| behavior | |
| establishmentMeans | |
| occurrenceStatus | |
| disposition | |

| _Organism terms_ | _Recommended_ |
| :-- | :---------- |
| organismScope | |

| _Event terms_ | _Recommended_ |
| :-- | :---------- |
| sampleSizeUnit | Ontology of Units of Measure |


| _Location terms_ | _Recommended_ |
| :-- | :---------- |
| higherGeographyID | Getty Thesaurus of Geographic Names |
| continent | Getty Thesaurus of Geographic Names |
| waterbody | Getty Thesaurus of Geographic Names |
| islandGroup | Getty Thesaurus of Geographic Names |
| island | Getty Thesaurus of Geographic Names |
| country | Getty Thesaurus of Geographic Names |
| countryCode | ISO 3166-1-alpha-2 |
| geodeticDatum | EPSG |
| verbatimCoordinateSystem | |
| verbatimSRS | EPSG |
| georeferenceVerificationStatus | {'requires verification', 'verified by collector', or 'verified by curator' } |


| _Identification terms_ | _Recommended_ |
| :-- | :---------- |
| identificationVerificationStatus | HISPID/ABCD |

| _Taxon terms_ | _Recommended_ |
| :-- | :---------- |
| taxonRank | |
| nomenclaturalCode | |
| taxonomicStatus | |

| _MeasurementOrFact terms_ | _Recommended_ |
| :-- | :---------- |
| measurementType | |
| measurementUnit | International System of Units (SI) |

| _ResourceRelationship terms_ | _Recommended_ |
| :-- | :---------- |
| relationshipOfResource | |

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
