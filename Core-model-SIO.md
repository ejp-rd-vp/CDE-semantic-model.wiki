### Semantic model figure

## Overall View (Color-coded for orientation in other model diagrams)
<p align="center">
    <a href="https://github.com/ejp-rd-vp/ERN-common-data-elements/blob/develop/images/Annotated%20General%20model%20SIO.png" target="_blank">
        <img src="https://github.com/ejp-rd-vp/ERN-common-data-elements/blob/develop/images/Annotated%20General%20model%20SIO.png">
    </a>
</p>
## More detail, showing two types of observations (still under consideration pending discussion with Michel)

<p align="center">
    <a href="https://github.com/ejp-rd-vp/ERN-common-data-elements/blob/develop/images/complete_data_model_SIO.png" target="_blank">
        <img src="https://github.com/ejp-rd-vp/ERN-common-data-elements/blob/develop/images/complete_data_model_SIO.png">
    </a>
</p>

***

### Example Turtle

```rdf
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix sio: <http://semanticscience.org/resource/> .
@prefix obo: <http://purl.obolibrary.org/obo/> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix dbsnp: <http://identifiers.org/dbsnp:> .
@prefix hgnc: <https://identifiers.org/hgnc:> .
@prefix bioass: <http://www.bioassayontology.org/bao#> .
@prefix rdcmeta: <http://rdf.biosemantics.org/ontologies/rd-connect/> .
@prefix ex: <http://example.org/> .

ex:geneX
    sio:has-role ex:generole ;
    a obo:NCIT_C16612 .

ex:generole
    sio:is-realized-in ex:geneticdiagnosticprocess ;
    a sio:role, bioass:BAO_0003064 ;
    rdfs:label "Target gene role" .

ex:geneticdiagnosticprocess
    sio:has-output dbsnp:rs121909098 ;
    sio:start-date "2020-10-18T13:00:00"^^<http://www.w3.org/2001/XMLSchema#dateTime> ;
    a obo:NCIT_C15709 ;
    rdfs:label "genetic diagnostic process" .

ex:patientID
    sio:denotes ex:patientrole ;
    sio:has-value "123456"^^<http://www.w3.org/2001/XMLSchema#int> ;
    a rdcmeta:Pseudonym, sio:identifier ;
    rdfs:label "123456" .

ex:patientX
    obo:RO_0002162 ex:patienttaxon ;
    sio:has-role ex:patientrole ;
    a sio:patient .

ex:patientrole
    sio:is-realized-in ex:geneticdiagnosticprocess ;
    a sio:patient-role, sio:role ;
    rdfs:label "Patient role" .

ex:patienttaxon
    a obo:NCBITaxon_9606 ;
    rdfs:label "some taxon" .

dbsnp:rs121909098
    a obo:SO_0000694, obo:VariO_0138 ;
    rdfs:label "rs121909098" .

obo:NCBITaxon_9606
    rdfs:label "Homo sapiens" .

obo:NCIT_C15709
    rdfs:label "Genetic Testing" .

obo:NCIT_C16612
    rdfs:label "Gene" .

obo:NCIT_C48664
    rdfs:label "Gene Identifier" .

obo:SO_0000694
    rdfs:label "SNP" .

obo:VariO_0138
    rdfs:label "Variant" .

rdcmeta:Pseudonym
    rdfs:label "Pseudonym" .

sio:identifier
    rdfs:label "identifier" .

sio:patient
    rdfs:label "Patient" .

sio:patient-role
    rdfs:label "Patient role" .

sio:role
    rdfs:label "Role" .

bioass:BAO_0003064
    rdfs:label "Target" .

<https://identifiers.org/hgnc:2928>
    sio:denotes ex:generole ;
    sio:has-value "HGNC 2928"@en ;
    a obo:NCIT_C48664, sio:identifier ;
    rdfs:label "HGNC:2928" .
```



### Core Concepts:

   * Identifier:  Base rdf:type [sio:identifier](https://semanticscience.org/resource/identifier): a label that specifically refers to (identifies) an entity (instance/type).
   * Entity:  Base rdf:type [sio:object](https://semanticscience.org/resource/object): An object is an entity that is wholly identifiable at any instant of time during which it exists.  The entity may be a Person or a Machine.  The entity MUST be involved in a Process via it's Role node.
   * Role: Base rdf:type [sio:role](https://semanticscience.org/resource/role): describes behaviours, rights and obligations of an entity in some particular circumstance.
   * Process:  Base rdf:type [sio:process](https://semanticscience.org/resource/process): identifiable only through the unfolding of time, has temporal parts, and unless otherwise specified/predicted, cannot be identified from any instant of time in which it exists.
   * Quality:  Base rdf:type [sio:quality](https://semanticscience.org/resource/quality): an attribute that is intrinsically associated with its bearer (or its parts), but whose presence/absence and observed/measured value may vary.
   * Measurement value OR quality OR phenotype:
      * specific type for quantitative rdf:type [sio:measurement-value](https://semanticscience.org/resource/measurement-value): a quantitative description that reflects the magnitude of some attribute.
      * specific base type for qualitative rdf:type [sio:object-quality](https://semanticscience.org/resource/object-quality)
         * e.g. [sio:phenotype](https://semanticscience.org/resource/phenotype):  an observable characteristic of an individual.


### Identification of Nodes

   * Every beige node must have a unique identifier
      * We recommend using the base URI of the overall document, followed by a document-fragment, followed by some unique id
         * e.g. http://ejp.org/thispatient123#role_AB443492
   * Regarding the re-use of nodes, we have the following advice:
      * Every measurement value or phenotype MUST have a novel unique identifier
      * Quality node URIs MAY be re-used to refer to the same quality of the same individual over multiple observations; however, distinct URIs MUST be anticipated by agents
         * (this recognizes that it will not always be possible for a data entry process to look-up the URI of the Quality node from a previous observation, or from another location where this Quality was observed)
      * Role node URIs MAY be re-used to refer to the same role of the same individual over multiple processes; however, distinct URIs MUST be anticipated by agents
         * (this recognizes that it will not always be possible for a data entry process to look-up the URI of the Role node from a previous observation, or from another location where this Role was manifest)
      * Process node URIs MUST NOT be re-used
      * Entity node URIs MAY be distinct; the identification of the same entity occurs via the Identifier node
      * Identifier node URIs MAY be distinct; the identification of the same identifier is the combination of identifier type and value (i.e. the id within a specific identifier namespace)

### Optional Nodes

   * Quality is an optional node, for a specific role/process
      * for example, the process of consent-taking is not measuring an "intrinsic attribute" of a Person
### Caveats

   * The SIO Ontology currently cannot adequately represent qualitative observations/measurements.  As such, we are modelling this using "has phenotype --> some phenotype/object-quality".  As such, this aspect of the model will likely change over the next few months.
   