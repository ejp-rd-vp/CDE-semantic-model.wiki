### Semantic model figure

<p align="center">
    <a href="https://github.com/ejp-rd-vp/ERN-common-data-elements/blob/develop/images/4_Care_pathway_SIO.png" target="_blank">
        <img src="https://github.com/ejp-rd-vp/ERN-common-data-elements/blob/develop/images/4_Care_pathway_SIO.png">
    </a>
</p>

***

### Example Turtle

<code><pre>
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix sio: <http://semanticscience.org/resource/> .
@prefix obo: <http://purl.obolibrary.org/obo/> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .

<http://example.org/process>
    sio:start-date "2020-10-18T13:00:00"^^<http://www.w3.org/2001/XMLSchema#dateTime> ;
    a obo:NCITC142427, obo:NCITC159705, sio:process .

obo:NCITC142427
    rdfs:label "clinical encounter"@en .

obo:NCITC159705
    rdfs:label "First confirmed visit"@en .

sio:process
    rdfs:label "process"@en .

</pre></code>