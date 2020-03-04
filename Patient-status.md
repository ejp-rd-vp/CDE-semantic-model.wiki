### Semantic model figure

<p align="center">
    <a href="https://drive.google.com/open?id=1w8yakn-boqg5-A_AvzKmsrWgiymADDtn" target="_blank">
        <img src="https://github.com/LUMC-BioSemantics/ERN-common-data-elements/blob/master/images/3_Patient_status.png">
    </a>
</p>

***

### ShEx

``` ShEx
PREFIX : <http://purl.org/biosemantics-lumc/shex/ern-common-data-elements/>
PREFIX obo: <http://purl.obolibrary.org/obo/>
PREFIX sio: <http://semanticscience.org/resource/>
PREFIX ncit: <http://ncicb.nci.nih.gov/xml/owl/EVS/Thesaurus.owl#>
PREFIX xsd: <http://www.w3.org/2001/XMLSchema#>
PREFIX snomedct: <http://purl.bioontology.org/ontology/SNOMEDCT/>
PREFIX hl7: <http://purl.bioontology.org/ontology/HL7/>


:personShape IRI {
  a [obo:NCBITaxon_9606];
  sio:SIO_000008 @:statusShape
}

:statusShape IRI {
  a [ncit:C25688];
  (sio:SIO_000300 [obo:PATO_0001421  snomedct:399307001 hl7:C4291647] |
  sio:SIO_000300 [obo:PATO_0001422];
  sio:SIO_000008 @:deathDateShape
  )
}

:deathDateShape IRI {
  a [ncit:C70810];
  sio:SIO_000300 xsd:dateTime
}
```

***

### Example turtle

```ttl
TODO
```