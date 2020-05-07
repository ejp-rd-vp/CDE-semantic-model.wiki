### Semantic model figure

<p align="center">
    <a href="https://github.com/ejp-rd-vp/ERN-common-data-elements/blob/develop/images/complete_data_model_SIO.png" target="_blank">
        <img src="https://github.com/ejp-rd-vp/ERN-common-data-elements/blob/develop/images/complete_data_model_SIO.png">
    </a>
</p>

***

### Core Concepts:

   * Identifier:  Base rdf:type [sio:identifier](https://semanticscience.org/resource/identifier): a label that specifically refers to (identifies) an entity (instance/type).
   * Role: Base rdf:type [sio:role](https://semanticscience.org/resource/role): describes behaviours, rights and obligations of an entity in some particular circumstance.
   * Entity:  Base rdf:type [sio:object](https://semanticscience.org/resource/object): An object is an entity that is wholly identifiable at any instant of time during which it exists.
   * Process:  Base rdf:type [sio:process](https://semanticscience.org/resource/process): identifiable only through the unfolding of time, has temporal parts, and unless otherwise specified/predicted, cannot be identified from any instant of time in which it exists.
   * Quality:  Base rdf:type [sio:quality](https://semanticscience.org/resource/quality): an attribute that is intrinsically associated with its bearer (or its parts), but whose presence/absence and observed/measured value may vary.
   * Measurement value OR quality OR phenotype:
      * specific type for quantitative rdf:type [sio:measurement-value](https://semanticscience.org/resource/measurement-value): a quantitative description that reflects the magnitude of some attribute.
      * specific base type for qualitative rdf:type [sio:object-quality](https://semanticscience.org/resource/object-quality)
         * e.g. [sio:phenotype](https://semanticscience.org/resource/phenotype):  an observable characteristic of an individual.
