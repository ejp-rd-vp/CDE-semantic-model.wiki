### Semantic model figure

<p align="center">
    <a href="https://github.com/ejp-rd-vp/ERN-common-data-elements/blob/develop/images/sio-model/2_Personal_information.png" target="_blank">
        <img src="https://github.com/ejp-rd-vp/ERN-common-data-elements/blob/develop/images/sio-model/2_Personal_information.png">
    </a>
</p>

***

### ShEx

Person's birthdate

``` ShEx
PREFIX : <http://purl.org/ejp-rd/cde/v020/shex/>
PREFIX obo: <http://purl.obolibrary.org/obo/>
PREFIX sio: <http://semanticscience.org/resource/>
PREFIX xsd: <http://www.w3.org/2001/XMLSchema#>


:personShape IRI {
  a [obo:NCBITaxon_9606];
  sio:SIO_000228 @:personRoleShape;
  sio:SIO_000217 @:birthDateQualityShape
}

:personRoleShape IRI {
  a [obo:OBI_0000093];
  sio:SIO_000356 @:birthDateProcessShape
}

:birthDateProcessShape IRI {
  sio:SIO_000229 @:birthDateOutputShape
}

:birthDateQualityShape IRI {
  a [obo:NCIT_C68615];
  sio:SIO_000642 @:birthDateOutputShape
}

:birthDateOutputShape IRI {
  a [sio:SIO_000340];
  sio:SIO_000300 xsd:dateTime
}
```

Person's gender

``` ShEx
PREFIX : <http://purl.org/ejp-rd/cde/v020/shex/>
PREFIX obo: <http://purl.obolibrary.org/obo/>
PREFIX sio: <http://semanticscience.org/resource/>
PREFIX snomedct: <http://purl.bioontology.org/ontology/SNOMEDCT/>


:personShape IRI {
  a [obo:NCBITaxon_9606];
  sio:SIO_000228 @:personRoleShape;
  sio:SIO_000217 @:genderQualityShape
}

:personRoleShape IRI {
  a [obo:OBI_0000093];
  sio:SIO_000356 @:genderProcessShape
}

:genderQualityShape IRI {
  a [obo:NCIT_C17357];
  sio:SIO_000642 @:genderOutputShape
}

:genderProcessShape IRI {
  sio:SIO_000229 @:genderOutputShape
}

:genderOutputShape IRI {
  a [sio:SIO_000340];
  a [snomedct:703118005 snomedct:394743007 snomedct:394744001 snomedct:703117000]
}
```

***

### Example turtle

An example rdf of person's birthdate

```ttl
@prefix : <http://purl.org/ejp-rd/cde/v020/example-rdf/> .
@prefix obo: <http://purl.obolibrary.org/obo/> .
@prefix sio: <http://semanticscience.org/resource/> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .


:person1 a obo:NCBITaxon_9606;
  sio:SIO_000228 :role1;
  sio:SIO_000217 :birthDateQuality .

:birthDateQuality a obo:NCIT_C68615;
  sio:SIO_000642  :birthDateOutput .

:role1 a obo:OBI_0000093;
  sio:SIO_000356 :birthDateProcess .

:birthDateProcess sio:SIO_000229 :birthDateOutput .

:birthDateOutput a sio:SIO_000340;
  sio:SIO_000300 "2020-02-31T12:00:00"^^xsd:dateTime .

```

An example rdf of person's gender

```ttl
@prefix : <http://purl.org/ejp-rd/cde/v020/example-rdf/> .
@prefix obo: <http://purl.obolibrary.org/obo/> .
@prefix sio: <http://semanticscience.org/resource/> .
@prefix snomedct: <http://purl.bioontology.org/ontology/SNOMEDCT/> .


:person1 a obo:NCBITaxon_9606;
  sio:SIO_000228 :role2;
  sio:SIO_000217 :genderQuality .

:role2 a obo:OBI_0000093;
  sio:SIO_000356 :genderProcess .

:genderQuality a obo:NCIT_C17357;
  sio:SIO_000642 :genderOutput .

:genderProcess sio:SIO_000229 :genderOutput .

:genderOutput a sio:SIO_000340, snomedct:703118005 .
```
