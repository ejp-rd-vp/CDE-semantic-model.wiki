### Semantic model figure

<p align="center">
    <a href="https://github.com/LUMC-BioSemantics/ERN-common-data-elements/blob/master/images/1_Pseudonym.png" target="_blank">
        <img src="https://github.com/LUMC-BioSemantics/ERN-common-data-elements/blob/master/images/1_Pseudonym.png">
    </a>
</p>

***

### ShEx

``` ShEx
PREFIX : <http://purl.org/ejp-rd/cde/v010/shex/>
PREFIX obo: <http://purl.obolibrary.org/obo/>
PREFIX dct: <http://purl.org/dc/terms/>
PREFIX edam: <http://edamontology.org/>
PREFIX xsd: <http://www.w3.org/2001/XMLSchema#>


:personShape IRI {
  a [obo:NCBITaxon_9606]
}

:identifierShape IRI {
  a [edam:data_0842];
  dct:identifier xsd:string;
  obo:IAO_0000219 @:personShape
}

```

***

### Example turtle

```ttl
@prefix : <http://purl.org/ejp-rd/cde/v010/example-rdf/> .
@prefix obo: <http://purl.obolibrary.org/obo/> .
@prefix dct: <http://purl.org/dc/terms/> .
@prefix edam: <http://edamontology.org/> .

:person1 a obo:NCBITaxon_9606.

:personID1
  a edam:data_0842;
  dct:identifier "13579";
  obo:IAO_0000219 :person1.

```