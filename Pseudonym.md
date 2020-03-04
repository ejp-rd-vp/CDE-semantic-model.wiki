### Semantic model figure

Notes: Pseudonym is modelled as a string.

<p align="center"> 
    <a href="https://drive.google.com/open?id=1c_13PbOMnmM7gt-0JH10q0pcFHLDdiXE" target="_blank">
        <img src="https://github.com/LUMC-BioSemantics/ERN-common-data-elements/blob/master/images/1_Pseudonym.png">
    </a>
</p>

***

### ShEx
``` ShEx
PREFIX : <http://purl.org/biosemantics-lumc/shex/ern-common-data-elements/>
PREFIX obo: <http://purl.obolibrary.org/obo/>
PREFIX dct: <http://purl.org/dc/terms/>
PREFIX edam: <http://edamontology.org/>
PREFIX xsd: <http://www.w3.org/2001/XMLSchema#>


:personShape IRI {
  a [obo:NCBITaxon_9606];
  ^obo:IAO_0000219 @:identifierShape
}

:identifierShape IRI {
  a [edam:data_0842];
  dct:identifier xsd:string
}
```

***

### Example turtle

```ttl
## TODO
```