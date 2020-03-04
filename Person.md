### Semantic model figure

<p align="center"> 
    <a href="https://drive.google.com/open?id=1HXyAfde8vmhn6yPiwlm37FpysIt9YqOS" target="_blank">
        <img src="https://github.com/LUMC-BioSemantics/ERN-common-data-elements/blob/master/images/0_Patient_role.png"> 
    </a>
</p>

***

### ShEx
``` ShEx
PREFIX : <http://purl.org/biosemantics-lumc/shex/ern-common-data-elements/>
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
@prefix : <http://purl.org/biosemantics-lumc/example-rdf/ern-common-data-elements/> .
@prefix obo: <http://purl.obolibrary.org/obo/> . 

:person1 a obo:NCBITaxon_9606;
  obo:RO_0000087 :personRole1.

:personRole1 a obo:OBI_0000093 .

```
