### Semantic model figure

<p align="center">
    <a href="https://github.com/ejp-rd-vp/ERN-common-data-elements/blob/develop/images/sio-model/8_Consent.png" target="_blank">
        <img src="https://github.com/ejp-rd-vp/ERN-common-data-elements/blob/develop/images/sio-model/8_Consent.png">
    </a>
</p>


***
### Example rdf (turtle)

```ttl
@prefix : <http://purl.org/ejp-rd/cde/v020/example-rdf/> .
@prefix sio: <http://semanticscience.org/resource/> .
@prefix obo: <http://purl.obolibrary.org/obo/> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .
@prefix prov: <http://www.w3.org/ns/prov#> .

:person_ a sio:SIO_000498 ;
    sio:has-role :role_ .

:role_ a obo:OBI_0000093 ;
    sio:SIO_000356 :process_ .

:process_ a obo:ICO_0000196 ;
    sio:SIO_000229 <http://example.org/my_consent_document.pdf> ;
    sio:000680 "2020-10-18T13:00:00"^^xsd:dateTime .  # has start time

<http://example.org/my_consent_document.pdf> a sio:SIO_000340, obo:OBIB_0000488 .
```

Mark's example

```ttl

@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix sio: <http://semanticscience.org/resource/> .
@prefix obo: <http://purl.obolibrary.org/obo/> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix dbsnp: <http://identifiers.org/dbsnp:> .
@prefix hgnc: <https://identifiers.org/hgnc:> .
@prefix bioass: <http://www.bioassayontology.org/bao#> .
@prefix rdcmeta: <http://rdf.biosemantics.org/ontologies/rd-connect/> .
@prefix ex: <http://example.org/> .

ex:consentingprocess
    sio:has-output <http://example.org/my_consent_document.pdf> ;
    sio:000680 "2020-10-18T13:00:00"^^<http://www.w3.org/2001/XMLSchema#dateTime> ;  # has start time
    a obo:ICO_0000196 ;
    rdfs:label "Consenting process" .

<http://example.org/my_consent_document.pdf>
    a obo:OBIB_0000488 ;
    rdfs:label "Consent Document" .

ex:patientID
    sio:denotes ex:patientrole ;
    sio:has-value "123456"^^<http://www.w3.org/2001/XMLSchema#int> ;
    a rdcmeta:Pseudonym, sio:identifier ;
    rdfs:label "123456" .

ex:patientX
    obo:RO_0002162 ex:patienttaxon ;
    sio:has-role ex:patientrole ;
    a sio:patient .

ex:patientrole
    sio:is-realized-in ex:consentingprocess ;
    a sio:patient-role, sio:role ;
    rdfs:label "Patient role" .

ex:patienttaxon
    a obo:NCBITaxon_9606 ;
    rdfs:label "some taxon" .

obo:ICO_0000196
    rdfs:label "Act of informed consenting" .

obo:NCBITaxon_9606
    rdfs:label "Homo sapiens" .

obo:OBIB_0000488
    rdfs:label "Willingness to be contacted for a research study" .

rdcmeta:Pseudonym
    rdfs:label "Pseudonym" .

sio:identifier
    rdfs:label "identifier" .

sio:patient
    rdfs:label "Patient" .

sio:patient-role
    rdfs:label "Patient role" .

sio:role
    rdfs:label "Role" .
```

### Validation artifacts 
##### ShEx figure

<p align="center">
    <a href="https://github.com/ejp-rd-vp/ERN-common-data-elements/blob/develop/images/shex/sio-model/8_Consent.png" target="_blank">
        <img src="https://github.com/ejp-rd-vp/ERN-common-data-elements/blob/develop/images/shex/sio-model/8_Consent.png">
    </a>
</p>


***
##### ShEx
``` ShEx
PREFIX : <http://purl.org/ejp-rd/cde/v020/shex/>
PREFIX obo: <http://purl.obolibrary.org/obo/> 
PREFIX sio: <http://semanticscience.org/resource/>
PREFIX xsd: <http://www.w3.org/2001/XMLSchema#> 
PREFIX prov: <http://www.w3.org/ns/prov#> 

:personShape IRI { 
  a [ sio:SIO_000498 ] ;
  sio:SIO_000228 @:roleShape 
}

:roleShape IRI {
  a [ obo:OBI_0000093 ] ;
  sio:SIO_000356 @:processShape
}

:processShape IRI {
  a [ obo:ICO_0000196 ] ;
  prov:startedAtTime xsd:dateTime ;
  sio:SIO_000229 @:consentShape
}

:consentShape IRI {
  a [ obo:OBIB_0000488 ] ;
  a [ sio:SIO_000340 ]
}
```
