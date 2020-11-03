### Semantic model figure

<p align="center">
    <a href="https://github.com/ejp-rd-vp/ERN-common-data-elements/blob/develop/images/sio-model/3_Patient_status.png" target="_blank">
        <img src="https://github.com/ejp-rd-vp/ERN-common-data-elements/blob/develop/images/sio-model/3_Patient_status.png">
    </a>
</p>

***

### ShEx

Person's status

``` ShEx
PREFIX : <http://purl.org/ejp-rd/cde/v020/shex/>
PREFIX obo: <http://purl.obolibrary.org/obo/>
PREFIX sio: <http://semanticscience.org/resource/>
PREFIX snomedct: <http://purl.bioontology.org/ontology/SNOMEDCT/>
PREFIX hl7: <http://purl.bioontology.org/ontology/HL7/>


:personShape IRI {
  a [obo:NCBITaxon_9606];
  sio:SIO_000228 @:personRoleShape;
  sio:SIO_000217 @:statusQualityShape
}

:personRoleShape IRI {
  a [obo:OBI_0000093];
  sio:SIO_000356 @:statusProcessShape
}

:statusProcessShape IRI {
  sio:SIO_000229 @:outputShape
}

:outputShape IRI {
  a [obo:PATO_0001422 obo:PATO_0001421  snomedct:399307001 hl7:C4291647]
}


:statusQualityShape IRI {
  a [obo:NCIT_C25688];
  sio:SIO_000642 @:outputShape
}
```

Person's dead date

``` ShEx
PREFIX : <http://purl.org/ejp-rd/cde/v020/shex/>
PREFIX obo: <http://purl.obolibrary.org/obo/>
PREFIX sio: <http://semanticscience.org/resource/>
PREFIX xsd: <http://www.w3.org/2001/XMLSchema#>


:personShape IRI {
  a [obo:NCBITaxon_9606];
  sio:SIO_000228 @:personRoleShape;
   sio:SIO_000217 @:deadDateQualityShape
}

:personRoleShape IRI {
  a [obo:OBI_0000093];
   sio:SIO_000356 @:deadDateProcessShape
}

:deadDateProcessShape IRI {
  sio:SIO_000229 @:deadDateOutputShape
}

:deadDateOutputShape IRI {
  a [sio:SIO_000340];
  sio:SIO_000300 xsd:dateTime
}


:deadDateQualityShape IRI {
  a [obo:NCIT_C70810];
  sio:SIO_000642 @:deadDateOutputShape
}
```

***

### Example turtle

An example rdf of person's status

```ttl
@prefix : <http://purl.org/ejp-rd/cde/v020/example-rdf/> .
@prefix obo: <http://purl.obolibrary.org/obo/> .
@prefix sio: <http://semanticscience.org/resource/> .

:person1
  a obo:NCBITaxon_9606;
  sio:SIO_000228 :role1;
  sio:SIO_000217 :quality1 . 


:role1 a obo:OBI_0000093;
  sio:SIO_000356 :statusProcess1 .


:statusProcess1 sio:SIO_000229 :statusOutput1 .

:statusOutput1 a obo:PATO_0001421 .


:quality1 a obo:NCIT_C25688;
  sio:SIO_000642 :statusOutput1 .
```

An example rdf of person's dead date

```ttl
@prefix : <http://purl.org/ejp-rd/cde/v020/example-rdf/> .
@prefix obo: <http://purl.obolibrary.org/obo/> .
@prefix sio: <http://semanticscience.org/resource/> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .

:person1
  a obo:NCBITaxon_9606;
  sio:SIO_000228 :role1;
  sio:SIO_000217 :quality2 . 

:role1 a obo:OBI_0000093;
  sio:SIO_000356 :statusProcess2 .

:statusProcess2 sio:SIO_000229 :statusOutput2 .

:statusOutput2 a sio:SIO_000340;
  sio:SIO_000300  "1990-01-01T01:12:50"^^xsd:dateTime .

:quality2 a obo:NCIT_C70810;
  sio:SIO_000642 :statusOutput2 .
```
