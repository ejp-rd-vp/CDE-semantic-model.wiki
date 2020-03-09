### Notes
- For the 'Classification of functioning/disability' (Patient’s disability profile according to International Classification of Functioning and Disability (ICF): Disability profile / Score. Open question: who calculates this score (the doctor or the patient)? 
- Here, we have only modelled the final score and not all the subscores.
- Here, We defined an instance describing the ‘Activity’ of collecting the score.
- todo: take a look at the domain-range of score-wasGeneratedBY-questionnaire

### Semantic model figure

<p align="center">
    <a href="https://github.com/LUMC-BioSemantics/ERN-common-data-elements/blob/master/images/10_Disability.png" target="_blank">
        <img src="https://github.com/LUMC-BioSemantics/ERN-common-data-elements/blob/master/images/10_Disability.png">
    </a>
</p>

***

### ShEx

``` ShEx
PREFIX : <http://purl.org/biosemantics-lumc/shex/ern-common-data-elements/>
PREFIX obo: <http://purl.obolibrary.org/obo/> 
PREFIX ncit: <http://ncicb.nci.nih.gov/xml/owl/EVS/Thesaurus.owl#>
PREFIX rdf: <https://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX snomedct: <http://purl.bioontology.org/ontology/SNOMEDCT/>
PREFIX xsd: <http://www.w3.org/2001/XMLSchema#>
PREFIX sio: <http://semanticscience.org/resource/>
PREFIX prov: <http://www.w3.org/ns/prov#>

:personShape IRI { 
  a [obo:NCBITaxon_9606];
  obo:RO_0000056 @:questionnaireShape
}

:questionnaireShape IRI {
  a [obo:NCIT_C121522 ncit:C130322]
} 

:percentageShape IRI {
 a [obo:NCIT_C25613];
 prov:wasGeneratedBy @:questionnaireShape; 
 sio:SIO_000300 xsd:string;
 (
  sio:SIO_000332 @:totalScaleScore; |
  sio:SIO_000332 @:disabilityScore
 )
}


:totalScaleScore IRI {
  a [obo:NCIT_C121531]
}  


:dayShape IRI {
  a [obo:NCIT_C25301];
  prov:wasGeneratedBy @:questionnaireShape;
  sio:SIO_000300 xsd:string;
  sio:SIO_000332 @:questionsScore
} 

:questionsScore IRI {
  a [obo:NCIT_C130916 obo:NCIT_C130917 obo:NCIT_C130918]
}


:disabilityScore IRI {
  a [snomedct:715823002]
} 

```

***

### Example turtle

An example rdf of `Pediatric Quality of Life Inventory` Questionnaire

```ttl
@prefix : <http://purl.org/biosemantics-lumc/example-rdf/ern-common-data-elements/> .
@prefix obo: <http://purl.obolibrary.org/obo/> . 
@prefix ncit: <http://ncicb.nci.nih.gov/xml/owl/EVS/Thesaurus.owl#> .
@prefix snomedct: <http://purl.bioontology.org/ontology/SNOMEDCT/> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .
@prefix sio: <http://semanticscience.org/resource/> .
@prefix prov: <http://www.w3.org/ns/prov#> .

:person1 a obo:NCBITaxon_9606;
  obo:RO_0000056 :qualityQuestionnaire1 .

:qualityQuestionnaire1 a obo:NCIT_C121522 .


:percentage1 a obo:NCIT_C25613;
  prov:wasGeneratedBy :qualityQuestionnaire1;
  sio:SIO_000300 "50"^^xsd:string;
  sio:SIO_000332 :totalScaleScore1 . 

:totalScaleScore1 a obo:NCIT_C121531.

```

An example rdf of `WHODAS 2.0` Questionnaire

```ttl
@prefix : <http://purl.org/ejp-rd/cde/v010/example-rdf/> .
@prefix obo: <http://purl.obolibrary.org/obo/> .
@prefix snomedct: <http://purl.bioontology.org/ontology/SNOMEDCT/> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .
@prefix sio: <http://semanticscience.org/resource/> .
@prefix prov: <http://www.w3.org/ns/prov#> .

:person1 a obo:NCBITaxon_9606;
  obo:RO_0000056 :whodasQuestionnaire1 .

:whodasQuestionnaire1 a obo:NCIT_C130322 .


:day1 a obo:NCIT_C25301;
  prov:wasGeneratedBy :whodasQuestionnaire1;
  sio:SIO_000300 "50"^^xsd:string;
  sio:SIO_000332 :questionsScore1 .

:questionsScore1 a obo:NCIT_C130916 .


:percentage2 a obo:NCIT_C25613;
  prov:wasGeneratedBy :whodasQuestionnaire1;
  sio:SIO_000300 "10"^^xsd:string;
  sio:SIO_000332 :disabilityScore1 .

:disabilityScore1 a snomedct:715823002 .
```