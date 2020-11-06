### Semantic model figure

<p align="center">
    <a href="https://github.com/ejp-rd-vp/CDE-semantic-model/blob/develop/images/sio-model/9_Biobanks.png" target="_blank">
        <img src="https://github.com/ejp-rd-vp/CDE-semantic-model/blob/develop/images/sio-model/9_Biobanks.png">
    </a>
</p>

***

### Example rdf (turtle)

```ttl
@prefix : <http://purl.org/biosemantics-lumc/example-rdf/ern-common-data-elements/> .
@prefix obo: <http://purl.obolibrary.org/obo/> . 
@prefix sio: <http://semanticscience.org/resource/> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .

:specimen_ a sio:SIO_010412 ;
  sio:SIO_000228 :role_ .

:role_ a obo:OBI_0000740 ;
  sio:SIO_000356 :storing_process_ .

:storing_process_ a obo:ICO_0000060 ;
  sio:SIO_000229 :biobank_ .

:biobank_ a obo:OMIABIS_0001078 ;
  sio:SIO_000300 "UK BioBank"^^xsd:string .
```

***

### Validation artifacts 
##### ShEx figure

<p align="center">
    <a href="https://github.com/ejp-rd-vp/CDE-semantic-model/blob/develop/images/shex/sio-model/9_Biobanks.png" target="_blank">
        <img src="https://github.com/ejp-rd-vp/CDE-semantic-model/blob/develop/images/shex/sio-model/9_Biobanks.png">
    </a>
</p>

***
##### ShEx

``` ShEx
PREFIX : <http://purl.org/ejp-rd/cde/v020/shex/>
PREFIX obo: <http://purl.obolibrary.org/obo/> 
PREFIX sio: <http://semanticscience.org/resource/>
PREFIX xsd: <http://www.w3.org/2001/XMLSchema#>

:specimenShape IRI {
  a [ sio:SIO_010412 ] ;
  sio:SIO_000228 @:roleShape
}

:roleShape IRI {
  a [ obo:OBI_0000740 ] ;
  sio:SIO_000356 @:storingprocessShape
}

:storingprocessShape IRI {
  a [ obo:ICO_0000060 ] ;
  sio:SIO_000229 @:biobankShape
}

:biobankShape IRI {
  a [ obo:OMIABIS_0001078 ] ;
  sio:SIO_000300 xsd:string
}
```