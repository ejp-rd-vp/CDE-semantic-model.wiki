### Notes
- We have added ‘no diagnosis’ as an option to the model for cases where no diagnosis is available. In addition phenotype and genotype can be collected for these patients.


### Semantic model figure

<p align="center">
    <a href="https://github.com/LUMC-BioSemantics/ERN-common-data-elements/blob/master/images/7_Undiagnosed.png" target="_blank">
        <img src="https://github.com/LUMC-BioSemantics/ERN-common-data-elements/blob/master/images/7_Undiagnosed.png">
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
PREFIX snomedct: <http://purl.bioontology.org/ontology/SNOMEDCT/>
PREFIX rdc: <http://rdf.biosemantics.org/ontologies/rd-connect/>

:personShape IRI { 
  a [obo:NCBITaxon_9606];
  sio:SIO_000008 @:uncertainDiagnosisShape;
  rdc:59e1324d_567b_42e1_bc88_203004e660da @:phenotypeShape;
  obo:GENO_0000222 @:variantShape 
}

:uncertainDiagnosisShape IRI {
  a [snomedct:282292002]
} 

:phenotypeShape IRI {
  a IRI /^http:\/\/purl.obolibrary.org\/obo\/HP_/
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
@prefix wdp: <https://www.wikidata.org/wiki/> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .
@prefix sio: <http://semanticscience.org/resource/> .
@prefix snomedct: <http://purl.bioontology.org/ontology/SNOMEDCT/> .
@prefix rdc: <http://rdf.biosemantics.org/ontologies/rd-connect/> .
@prefix dct: <http://purl.org/dc/terms/> .

:person1 a obo:NCBITaxon_9606;
  sio:SIO_000008 :uncertainDiagnosis1;
  rdc:59e1324d_567b_42e1_bc88_203004e660da :phenotype1;
  obo:GENO_0000222 :variant1 .

:uncertainDiagnosis1 a snomedct:282292002 .

:phenotype1 a obo:HP_0001249 . 

:variant1 a obo:VariO_0001;
  wdp:Property:P3331 "NM_004006.2:c.4375C>T"^^xsd:string;
  sio:SIO_000628 <http://identifiers.org/HGNC:2928> .

<http://identifiers.org/HGNC:2928> a obo:NCIT_C16612;
  dct:identifier "HGNC:2928"^^xsd:string .

```