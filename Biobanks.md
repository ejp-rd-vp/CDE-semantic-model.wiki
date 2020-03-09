### Semantic model figure

<p align="center">
    <a href="https://github.com/LUMC-BioSemantics/ERN-common-data-elements/blob/master/images/9_Biobanks.png" target="_blank">
        <img src="https://github.com/LUMC-BioSemantics/ERN-common-data-elements/blob/master/images/9_Biobanks.png">
    </a>
</p>

***

### ShEx

``` ShEx
PREFIX : <http://purl.org/biosemantics-lumc/shex/ern-common-data-elements/>
PREFIX obo: <http://purl.obolibrary.org/obo/> 
PREFIX rdc: <http://rdf.biosemantics.org/ontologies/rd-connect/>

:personShape IRI { 
  a [obo:NCBITaxon_9606];
  rdc:6c9783cd_d632_4e8b_bc0c_a83ea200f1b1 @:biobankShape
}

:biobankShape IRI {
  a [obo:OMIABIS_0000010]
} 

```

***

### Example turtle

```ttl
@prefix : <http://purl.org/biosemantics-lumc/example-rdf/ern-common-data-elements/> .
@prefix obo: <http://purl.obolibrary.org/obo/> . 
@prefix rdc: <http://rdf.biosemantics.org/ontologies/rd-connect/> .

:person1 a obo:NCBITaxon_9606;
  rdc:6c9783cd_d632_4e8b_bc0c_a83ea200f1b1 :biobank1 .

:biobank1 a obo:OMIABIS_0000010 .

```