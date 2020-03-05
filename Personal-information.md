### Notes
- For 'Date of birth': We initially used the predicate foaf:birthday, however here the date of birth is described in mm-dd, but we want to describe it in mm-dd-yyyy. We now created a new instance describing ‘date of birth’ using the NCIT class ‘Birth Date’. To this instance we have then attached xsd:DateTime with the predicate sio:has_value.
- For 'Sex': We consider the patient's sex at birth. These can be 'Female', 'Male', 'Undetermined', or 'Foetus' (unknown). Undetermined means that it is not possible to determine the sex, e.g. due to sexual disorders.

### Semantic model figure

<p align="center">
    <a href="https://drive.google.com/open?id=1AOZLvur8nIQxq40Cntql4ZIFctdJc3XT" target="_blank">
        <img src="https://github.com/LUMC-BioSemantics/ERN-common-data-elements/blob/master/images/2_Personal_information.png">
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


:personShape IRI {
  a [obo:NCBITaxon_9606];
  sio:SIO_000011 @:birthDateShape;
  obo:ERO_0001966 @:genderShape
}

:birthDateShape IRI {
  a [ncit:C68615];
  sio:SIO_000300 xsd:dateTime
}

:genderShape IRI {
  a [ncit:C28421];
  sio:SIO_000300 [snomedct:703118005 snomedct:394743007 snomedct:394744001 snomedct:703117000]
}

```

***

### Example turtle

```ttl
TODO
```