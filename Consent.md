### Semantic model figure

<p align="center">
    <a href="https://github.com/LUMC-BioSemantics/ERN-common-data-elements/blob/master/images/8_Consent.png" target="_blank">
        <img src="https://github.com/LUMC-BioSemantics/ERN-common-data-elements/blob/master/images/8_Consent.png">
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
  sio:SIO_000008 @:futureResearchShape;
  sio:SIO_000008 @:secondaryUseShape
}

:futureResearchShape IRI {
  a [obo:ICO_0000149];
  sio:SIO_000300 [obo:NCIT_C49488 obo:NCIT_C49487]
} 

:secondaryUseShape IRI {
  a [obo:ICO_0000181];
  sio:SIO_000300 [obo:NCIT_C49488 obo:NCIT_C49487]
} 

```

***

### Example turtle

```ttl
@prefix : <http://purl.org/biosemantics-lumc/example-rdf/ern-common-data-elements/> .
@prefix obo: <http://purl.obolibrary.org/obo/> . 
@prefix sio: <http://semanticscience.org/resource/> .

:person1 a obo:NCBITaxon_9606;
  sio:SIO_000008 :futureResearch1;
  sio:SIO_000008 :secondaryUse1 .

:futureResearch1 a obo:ICO_0000149;
  sio:SIO_000300 obo:NCIT_C49488 .

:secondaryUse1 a obo:ICO_0000181;
  sio:SIO_000300 obo:NCIT_C49487 .

```