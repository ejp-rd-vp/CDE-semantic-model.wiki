
# Semantic data model of the set of common data elements for rare disease registration
![GitHub](https://img.shields.io/github/license/ejp-rd-vp/CDE-semantic-model)
![GitHub tag (latest by date)](https://img.shields.io/github/v/tag/ejp-rd-vp/CDE-semantic-model)

> To make rare disease registry data Interoperable (the <b>I</b> in FAIR).

In this work we present a semantic data model for [the set of common data elements for rare diseases registration](https://eu-rd-platform.jrc.ec.europa.eu/sites/default/files/CDS/EU_RD_Platform_CDS_Final.pdf) recommended by the European commission Joint Research Centre. We proposed a semantic data model for these data elements.

# *IMPORTANT ANNOUNCEMENT!*
This Github repository is currently deprecated, The new stable version of this semantic model is maintained as Clinical And Registry Entries (CARE) Semantic Model. This model is maintained at this different [Github registry](https://github.com/ejp-rd-vp/CARE-Semantic-Model)

## CDE modules overview

The figure below gives an overview of upper level concepts and properties used in our cde model.

<p align="center"> 
	<img src="https://raw.githubusercontent.com/ejp-rd-vp/CDE-semantic-model/master/Images/Core_model.png"> 
	<p align="center">Figure 1: Common data element overall semantic model </p> 

</p> 
<hr>

<p align="center"> 
	<img src="https://raw.githubusercontent.com/ejp-rd-vp/CDE-semantic-model/master/Images/Metadata_context.png"> 
	<p align="center">Figure 2: Observation context metadata layer </p> 

</p> 
<hr>

You can browse different CDE modules by visiting the links below.

Patient personal information:
* [Birthyear](https://github.com/ejp-rd-vp/CDE-semantic-model/blob/master/docs/Birthyear.md) - describes patient year of birth
* [Birthdate](https://github.com/ejp-rd-vp/CDE-semantic-model/blob/master/docs/Birthdate.md) - describes patient date of birth
* [Sex](https://github.com/ejp-rd-vp/CDE-semantic-model/blob/master/docs/Sex.md) - describes patient sex at birth
* [Body measurement](docs/Body_measurement.md) - describes patient physical measurement of the body. 

Participation status:
* [Status](https://github.com/ejp-rd-vp/CDE-semantic-model/blob/master/docs/Status.md) - describes patient alive or dead status
* [Deathdate](https://github.com/ejp-rd-vp/CDE-semantic-model/blob/master/docs/Deathdate.md) - describes patient date of death

Medical history:
* [First confirmed visit](https://github.com/ejp-rd-vp/CDE-semantic-model/blob/master/docs/First_visit.md) - describes patient first contact with specialized center
* [Symptoms onset](https://github.com/ejp-rd-vp/CDE-semantic-model/blob/master/docs/Symptoms_onset.md) - describes patient signs/symptoms onset

Conditions and medical findings:
* [Diagnosis](https://github.com/ejp-rd-vp/CDE-semantic-model/blob/master/docs/Diagnosis.md) - describes patient disease diagnosis
* [Symptoms and phenotype assessment](https://github.com/ejp-rd-vp/CDE-semantic-model/blob/master/docs/Symptoms.md) - describes patient date of signs/symptoms and its onset
* [Genetic information](https://github.com/ejp-rd-vp/CDE-semantic-model/blob/master/docs/Genotype.md) - describes genetic diagnosis retained by the specialized center
* [Disability](https://github.com/ejp-rd-vp/CDE-semantic-model/blob/master/docs/Disability.md) - describes patientCore_model.png disability score
* [Laboratory Measurement](https://github.com/ejp-rd-vp/CDE-semantic-model/blob/master/docs/Laboratory.md) - describes patient laboratory measurements.
* [Imaging](https://github.com/ejp-rd-vp/CDE-semantic-model/blob/master/docs/maging.md) - capture any patient medical imaging data.

Research availability and consent:
* [Biobank](https://github.com/ejp-rd-vp/CDE-semantic-model/blob/master/docs/Biobank.md) - describes availability of subject's samples in a biobank
* [Consent](https://github.com/ejp-rd-vp/CDE-semantic-model/blob/master/docs/Consent.md) - describes consent given by a subject

Treatment-related interventions:
* [Medications](https://github.com/ejp-rd-vp/CDE-semantic-model/blob/master/docs/Medication.md) - describes patient medications based on a prescription.
* [Treatment/Therapy](https://github.com/ejp-rd-vp/CDE-semantic-model/blob/master/docs/Intervention.md) - describes any component presented in treatment  and therapy procedures.

Clinical trials:
* [Clinical Trials](https://github.com/ejp-rd-vp/CDE-semantic-model/blob/master/docs/Clinical_trials.md) - describes patient participation in clinical trials.

##  Moving to the new version 2.0.0

While considerable time was spent on the first generation of CDE models, the final published set remained inconsistent in a number of ways:

1) Nodes had different numbers of ontological annotations, with no justification
2) The CDE models adopted the high-level CDEs defined by the RD Platform, which were often aggregations of individual data elements.  As a consequence:

    a) Registries did not always have all of the individual subcomponents to fulfil the model
    
    b) It was unclear what to do when a model couldn't be filled
    
    c) This led to data loss, when those data elements were not FAIR-transformed

3) Date/time were sometimes included in the model, and sometimes not
4) The CSV files all had a distinct structure, meaning each one needed fairly specialized code to generate. For more information about how to implement our CDE semantic model, click [here](https://github.com/ejp-rd-vp/CDE-semantic-model-implementations).
5) There was no easy way to aggregate various observations together that might be related (e.g. the observations/interventions made during the course of a COVID infection)

## Features of the new version:

1) The overall model is identical to the original Core CDE model ([Figure 1](/Images/0.Unified_CDE_model.png)).
2) Only one data element is modeled at a time; if you do not have that element, you do not use that model
3) Every element of the model has an "upper ontology" type (e.g. "process") and a domain-specific type (e.g. "blood pressure measurement process").  Exactly two types per node.
4) Date/Time is now considered metadata of the data model.  Even in the case where date/time are the core observation of the model (e.g. date of symptom onset) Thus, all models are identical in structure and metadata ([Figure 2](/Images/context_metadata.png)).
5) This metadata takes the form of a "context" node (i.e. an RDF Quad, rather than an RDF Triple), which is annotated with various things.  In addition, the context node becomes "part of" a patient's overall timeline, which itself is modeled in RDF and creates a larger grouping of all observations about a patient.
6) In addition to being "part of" a patient's timeline, context nodes _can be_ grouped into other arbitrary collections reflecting other kinds of groupings (like the COVID-19 infection scenario described above).  Its not mandatory to implement this in your model - it is merely made possible by this new model, which was not the case with the Version 1 models.
  

## Cite us
To cite this model please use this publication [Semantic modeling of common data elements for rare disease registries, and a prototype workflow for their deployment over registry data](https://doi.org/10.1186/s13326-022-00264-6).

## Feedback
Your feedback is more than welcome it will help us improve our semantic data model. Please use [github issues](https://github.com/ejp-rd-vp/ERN-common-data-elements/issues) to provide your feedback.

## Acknowledgement
This work was done in the [European Joint Programme on Rare Diseases (EJP RD)](https://www.ejprarediseases.org/) project which has received funding from the European Union's Horizon 2020 research and innovation programme under grant agreement N°82557.  
![EU logo](https://github.com/ejp-rd-vp/smart-guidance/blob/main/images/eu-flag.png?raw=true)  


