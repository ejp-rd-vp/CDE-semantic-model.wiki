### Semantic model figure

<p align="center">
    <a href="https://github.com/LUMC-BioSemantics/ERN-common-data-elements/blob/master/images/0_Patient_role.png" target="_blank">
        <img src="https://github.com/LUMC-BioSemantics/ERN-common-data-elements/blob/master/images/0_Patient_role.png">
    </a>
</p>

***

### ShEx

``` ShEx
PREFIX : <http://purl.org/ejp-rd/cde/v010/shex/>
PREFIX obo: <http://purl.obolibrary.org/obo/> 

:personShape IRI { 
  a [obo:NCBITaxon_9606];
  obo:RO_0000087 @:personRoleShape
}

:personRoleShape IRI {
  a [obo:OBI_0000093]
} 

```

***

### Example turtle

```ttl
@prefix : <http://purl.org/ejp-rd/cde/v010/example-rdf/> .
@prefix obo: <http://purl.obolibrary.org/obo/> .

:person1 a obo:NCBITaxon_9606;
  obo:RO_0000087 :personRole1 .

:personRole1 a obo:OBI_0000093 .
```

