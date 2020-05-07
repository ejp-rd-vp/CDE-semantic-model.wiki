### Semantic model figure

<p align="center">
    <a href="https://github.com/ejp-rd-vp/ERN-common-data-elements/blob/develop/images/complete_data_model_SIO.png" target="_blank">
        <img src="https://github.com/ejp-rd-vp/ERN-common-data-elements/blob/develop/images/complete_data_model_SIO.png">
    </a>
</p>

***

### Core Concepts:

   * Identifier:  Base rdf:type [sio:identifier](https://semanticscience.org/resource/identifier)
   * Role: Base rdf:type [sio:role](https://semanticscience.org/resource/role)
   * Entity:  Base rdf:type [sio:object](https://semanticscience.org/resource/object)
   * Process:  Base rdf:type [sio:process](https://semanticscience.org/resource/process)
   * Quality:  Base rdf:type [sio:quality](https://semanticscience.org/resource/quality)
   * Measurement value OR quality OR phenotype:
      * specific type for quantitative rdf:type [sio:measurement-value](https://semanticscience.org/resource/measurement-value) 
      * specific type for qualitative rdf:type [sio:object-quality](https://semanticscience.org/resource/object-quality)
