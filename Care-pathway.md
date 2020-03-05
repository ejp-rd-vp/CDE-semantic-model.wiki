### Notes
- 'First contact with specialised centre' (Date of first contact with specialised centre): Date (dd/mm/yyyy). This refers to the specialised center in the ERN. Only specialized centers can fill in the database. Open questions: ehat if people move or go to different specialized centers?

### Semantic model figure

<p align="center">
    <a href="https://drive.google.com/open?id=10kokKPHOK6v63yirSlccEnzBdHGjj8Pf" target="_blank">
        <img src="https://github.com/LUMC-BioSemantics/ERN-common-data-elements/blob/master/images/4_Care_pathway.png">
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
PREFIX loinc: <http://purl.bioontology.org/ontology/LNC/>


:personShape IRI {
    a [obo:NCBITaxon_9606];
    obo:RO_0000056 @:visitShape
}

:visitShape IRI {
    a [ncit:C39564];
    sio:SIO_000008 @:visitDateShape
}

:visitDateShape IRI {
    a [loinc:MTHU048806];
    sio:SIO_000300 xsd:dateTime
}
```

***

### Example turtle

```ttl
TODO
```