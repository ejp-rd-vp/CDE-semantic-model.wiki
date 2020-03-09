### Semantic model figure

<p align="center">
    <a href="https://github.com/LUMC-BioSemantics/ERN-common-data-elements/blob/master/images/6_Genetic_diagnosis.png" target="_blank">
        <img src="https://github.com/LUMC-BioSemantics/ERN-common-data-elements/blob/master/images/6_Genetic_diagnosis.png">
    </a>
</p>

***

### ShEx

``` ShEx
PREFIX : <http://purl.org/biosemantics-lumc/shex/ern-common-data-elements/>
PREFIX obo: <http://purl.obolibrary.org/obo/> 
PREFIX ncit: <http://ncicb.nci.nih.gov/xml/owl/EVS/Thesaurus.owl#>
PREFIX rdf: <https://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX wdp: <https://www.wikidata.org/wiki/>
PREFIX xsd: <http://www.w3.org/2001/XMLSchema#>
PREFIX sio: <http://semanticscience.org/resource/>
PREFIX dct: <http://purl.org/dc/terms/>

:personShape IRI { 
  a [obo:NCBITaxon_9606];
  obo:ERO_0002100 @:geneticDiagnosisShape
}

:geneticDiagnosisShape IRI {
  a [ncit:C20826];
  rdf:value @:variantShape
} 

:variantShape IRI {
  a [obo:VariO_0001];
  wdp:Property:P3331 xsd:string+;
  sio:SIO_000628 @:geneShape
} 

:geneShape IRI  /^http:\/\/identifiers.org\// {
  a [obo:NCIT_C16612];
  dct:identifier xsd:string
} 

```

***

### Example turtle

```ttl
@prefix : <http://purl.org/biosemantics-lumc/example-rdf/ern-common-data-elements/> .
@prefix obo: <http://purl.obolibrary.org/obo/> . 
@prefix ncit: <http://ncicb.nci.nih.gov/xml/owl/EVS/Thesaurus.owl#> .
@prefix rdf: <https://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix wdp: <https://www.wikidata.org/wiki/> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .
@prefix sio: <http://semanticscience.org/resource/> .
@prefix dct: <http://purl.org/dc/terms/> .

:person1 a obo:NCBITaxon_9606;
  obo:ERO_0002100 :geneticDiagnosis1 .

:geneticDiagnosis1 a ncit:C20826;
  rdf:value :variant1 .

:variant1 a obo:VariO_0001;
  wdp:Property:P3331 "NM_004006.2:c.4375C>T"^^xsd:string;
  sio:SIO_000628 <http://identifiers.org/HGNC:2928> .

<http://identifiers.org/HGNC:2928> a obo:NCIT_C16612;
  dct:identifier "HGNC:2928"^^xsd:string .

```