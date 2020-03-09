### Notes
- 'Age at onset' (Age at which symptoms/signs first appeared). These can be 'Antenatal', 'At birth', 'Date (dd/mm/yyyy)', or 'Undetermined'.
- 'Diagnosis of the rare disease' (Diagnosis retained by the specialised centre): Orpha code (strongly recommended - see link) / Alpha code / ICD-9 code / ICD-9 CM code / ICD-10 code. In case of non-rare disease where no Orpha code is available the Disease ontology should be used.


### Semantic model figure

<p align="center">
    <a href="https://github.com/LUMC-BioSemantics/ERN-common-data-elements/blob/master/images/5_Disease_history_and_diagnosis.png" target="_blank">
        <img src="https://github.com/LUMC-BioSemantics/ERN-common-data-elements/blob/master/images/5_Disease_history_and_diagnosis.png">
    </a>
</p>

***

### ShEx

``` ShEx
PREFIX : <http://purl.org/ejp-rd/cde/v010/shex/>
PREFIX obo: <http://purl.obolibrary.org/obo/>
PREFIX sio: <http://semanticscience.org/resource/>
PREFIX xsd: <http://www.w3.org/2001/XMLSchema#>
PREFIX loinc: <http://purl.bioontology.org/ontology/LNC/>
PREFIX efo: <http://www.ebi.ac.uk/efo/>
PREFIX rdf: <https://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX snomedct: <http://purl.bioontology.org/ontology/SNOMEDCT/>


:personShape IRI {
  a [obo:NCBITaxon_9606];
  obo:ERO_0002100 @:diagnosisShape;
  sio:SIO_000008 @:symptomAgeShape
}

:diagnosisShape IRI {
  a [sio:SIO_001331];
  sio:SIO_000008 @:diagnosisAgeShape;
  rdf:value @:diagnosisCodeShape
}

:diagnosisCodeShape IRI {
  a IRI /^http:\/\/www.orpha.net\/ORDO\/Orphanet_/
}


:diagnosisAgeShape IRI{
  a [efo:EFO_0004918];
  (sio:SIO_000300 xsd:dateTime |
  sio:SIO_000300 @:diagnosisAgeValueShape
  )
}

:diagnosisAgeValueShape IRI {
  a [loinc:LP91394-4 snomedct:263675000 snomedct:373068000]
}

:symptomAgeShape IRI {
  a [obo:NCIT_C124353];
  (sio:SIO_000300 xsd:dateTime|
  sio:SIO_000300 @:symptomAgeValueShape
  )
}

:symptomAgeValueShape IRI {
 a [obo:HP_0030674 obo:HP_0003577 snomedct:373068000]
}
```

***

### Example turtle

```ttl
@prefix : <http://purl.org/ejp-rd/cde/v010/example-rdf/> .
@prefix obo: <http://purl.obolibrary.org/obo/> .
@prefix sio: <http://semanticscience.org/resource/> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .
@prefix efo: <http://www.ebi.ac.uk/efo/> .
@prefix rdf: <https://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix snomedct: <http://purl.bioontology.org/ontology/SNOMEDCT/> .

:person1
  a obo:NCBITaxon_9606;
  obo:ERO_0002100 :diagnosis1;
  sio:SIO_000008 :symptomAge1 .

:diagnosis1
  a sio:SIO_001331;
  sio:SIO_000008 :diagnosisAge1;
  rdf:value :diagnosisCode1 .

:diagnosisCode1
   a <http://www.orpha.net/ORDO/Orphanet_377793> .

:diagnosisAge1
  a efo:EFO_0004918;
  sio:SIO_000300 "2020-01-05T00:00:00"^^xsd:dateTime .

:symptomAge1
  a obo:NCIT_C124353;
  sio:SIO_000300 :diagnosisAgeValue1 .

:diagnosisAgeValue1
  a snomedct:373068000 .
```
