### Notes
- 'First contact with specialised centre' (Date of first contact with specialised centre): Date (dd/mm/yyyy). This refers to the specialised center in the ERN. Only specialized centers can fill in the database. Open questions: ehat if people move or go to different specialized centers?

### Semantic model figure

<p align="center">
    <a href="https://github.com/LUMC-BioSemantics/ERN-common-data-elements/blob/master/images/4_Care_pathway.png" target="_blank">
        <img src="https://github.com/LUMC-BioSemantics/ERN-common-data-elements/blob/master/images/4_Care_pathway.png">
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


:personShape IRI {
    a [obo:NCBITaxon_9606];
    obo:RO_0000056 @:visitShape
}

:visitShape IRI {
    a [obo:NCIT_C39564];
    sio:SIO_000008 @:visitDateShape
}

:visitDateShape IRI {
    a [loinc:MTHU048806];
    sio:SIO_000300 xsd:dateTime
}

```

***

### Example turtle

```ttl
@prefix : <http://purl.org/ejp-rd/cde/v010/example-rdf/> .
@prefix obo: <http://purl.obolibrary.org/obo/> .
@prefix sio: <http://semanticscience.org/resource/> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .
@prefix loinc: <http://purl.bioontology.org/ontology/LNC/> .

:person1
  a obo:NCBITaxon_9606 ;
  obo:RO_0000056 :visit1 .

:visit1
  a obo:NCIT_C39564 ;
  sio:SIO_000008  :visitDate1 .

:visitDate1
  a loinc:MTHU048806 ;
  sio:SIO_000300 "2020-01-01T10:10:10"^^xsd:dateTime .

```
