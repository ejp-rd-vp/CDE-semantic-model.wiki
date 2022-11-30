# Semantic data model of the set of common data elements for rare disease registration

***
> ###  Status: The rdf model is still in an early development stage. The current version of the model is intended for internal use and testing purpose only.  

There are two versions of the model(s). Both versions of the model(s) uses the [SemanticScience Integrated Ontology](https://github.com/MaastrichtU-IDS/semanticscience) as an overarching framework for scholarly knowledge representation, into which these facets are mapped and organized.

***
## CDE modules overview

The figure below gives an overview of upper level concepts and properties used in our cde model.

<p align="center"> 
	<img src="https://github.com/ejp-rd-vp/CDE-semantic-model/blob/develop/Images/0.Unified_CDE_model.png"> 
	<p align="center">Figure 1: Common data element overall semantic model </p> 

</p> 
<hr>

<p align="center"> 
	<img src="https://github.com/ejp-rd-vp/CDE-semantic-model/blob/develop/Images/context_metadata.png"> 
	<p align="center">Figure 2: Observation context metadata layer </p> 

</p> 
<hr>

_To make rare disease registry data Interoperable (the 'I' in FAIR). Version 0.2.0. License CC0._

Here, we present a semantic data model of [the set of common data elements for rare diseases registration](https://eu-rd-platform.jrc.ec.europa.eu/sites/default/files/CDS/EU_RD_Platform_CDS_Final.pdf) recommended by the European commission joint research centre. There are 16 data elements: ‘Pseudonym’, ‘Date of Birth’, ‘Sex’, ‘Patient’s status’, ‘Date of death’, ‘First contact with specialised centre’, ‘Age at onset’, Age at diagnosis’, ‘Diagnosis of the rare disease’, ‘Genetic diagnosis’, ‘Undiagnosed case’, ‘Agreement to be contacted for research purposes’, ‘Consent to the reuse of data’, ’Biological sample’, ‘Link to a biobank’, ‘Classification of functioning/disability’.

The semantic data model is presented below in 11 modules describing the different 16 data elements. Central to each module is the 'person'. Each module has in addition different characteristics assigned to the person.

### Modules (v1.0.0)
  * [Pseudonym](https://github.com/ejp-rd-vp/ERN-common-data-elements/wiki/Pseudonym-SIO)
  * [Personal information](https://github.com/ejp-rd-vp/ERN-common-data-elements/wiki/Personal-information-SIO)
  * [Patient status](https://github.com/ejp-rd-vp/ERN-common-data-elements/wiki/Patient-status-SIO)
  * [Care pathway](https://github.com/ejp-rd-vp/ERN-common-data-elements/wiki/Care-pathway-SIO)
  * [Disease history and diagnosis](https://github.com/ejp-rd-vp/ERN-common-data-elements/wiki/Disease-history-and-diagnosis-SIO)
  * [Genetic diagnosis](https://github.com/ejp-rd-vp/ERN-common-data-elements/wiki/Genetic-diagnosis-SIO)
  * [Undiagnosed](https://github.com/ejp-rd-vp/ERN-common-data-elements/wiki/Undiagnosed-SIO)
  * [Consent](https://github.com/ejp-rd-vp/ERN-common-data-elements/wiki/Consent-SIO)
  * [Biobanks](https://github.com/ejp-rd-vp/ERN-common-data-elements/wiki/Biobanks-SIO)
  * [Disability](https://github.com/ejp-rd-vp/ERN-common-data-elements/wiki/Disability-SIO)

### Modules (v2.0.0)
* [Birthdate](https://github.com/ejp-rd-vp/ERN-common-data-elements/wiki/2.Birthdate.md) 
* [Sex](https://github.com/ejp-rd-vp/ERN-common-data-elements/wiki2.Sex.md)
* [Status](https://github.com/ejp-rd-vp/ERN-common-data-elements/wiki/3.Status.md) 
* [Date of death](https://github.com/ejp-rd-vp/ERN-common-data-elements/wiki/3.Date_of_death.md)
* [First confirmed visit](dhttps://github.com/ejp-rd-vp/ERN-common-data-elements/wiki/4.Care_pathway.md)
* [Diagnosis](https://github.com/ejp-rd-vp/ERN-common-data-elements/wiki/6.Diagnosis.md)
* [Date of diagnosis](https://github.com/ejp-rd-vp/ERN-common-data-elements/wiki/5.Date_of_diagnosis.md) 
* [Date of Symptom](https://github.com/ejp-rd-vp/ERN-common-data-elements/wiki/5.Date_of_symptom.md) 
* [Genotype](https://github.com/ejp-rd-vp/ERN-common-data-elements/wiki/6.Genotype.md)
* [Phenotype](https://github.com/ejp-rd-vp/ERN-common-data-elements/wiki/6.Phenotype.md)
* [Biobank](https://github.com/ejp-rd-vp/ERN-common-data-elements/wiki/7.Biobank.md)
* [Consent](https://github.com/ejp-rd-vp/ERN-common-data-elements/wiki/7.Consent.md)
* [Disability](https://github.com/ejp-rd-vp/ERN-common-data-elements/wiki/8.Disability.md)

Domain specfic common data element (DCDE) representations:

* [Body measurement](https://github.com/ejp-rd-vp/ERN-common-data-elements/wiki/DCDE_body_measurement.md)
* [Laboratory Measurement](https://github.com/ejp-rd-vp/ERN-common-data-elements/wiki/DCDE_lab_measurement.md) 
* [Imaging](https://github.com/ejp-rd-vp/ERN-common-data-elements/wiki/DCDE_imaging.md)
* [Medications](https://github.com/ejp-rd-vp/ERN-common-data-elements/wiki/DCDE_medications.md)
* [Treatment/Therapy](https://github.com/ejp-rd-vp/ERN-common-data-elements/wiki/DCDE_treatment.md)
* [Clinical Trials](https://github.com/ejp-rd-vp/ERN-common-data-elements/wiki/DCDE_clinical_trials.md)
   
## General notes
- The relationships defined in this semantic data model are all based on assigning characteristics to the patient/person. If multiple forms are filled in per patient/person we need to include clinical visits, including dates etc.
- In this data model we have used **snomed**, which has a licence, which considerations do we need to take here when thinking about reusability within multiple countries?


## Feedback
Your feedback is more than welcome it will help us improve our semantic data model. Please use [github issues](https://github.com/ejp-rd-vp/ERN-common-data-elements/issues) to provide your feedback. If you are new to github please see [this video](https://www.youtube.com/watch?v=TJlYiMp8FuY) to know more about github issues.