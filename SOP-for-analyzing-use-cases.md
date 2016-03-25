1. Create user narrative (describe workflow)
2. Collect description of Project/Data 
3. Map project to data model
4. Extract identifier requirements
5. Collect project metadata 
6. Define development tasks
7. Technical implementation of tasks
8. Cooperation between data contributor and curators to accomplish tasks
9. Evaluation

## 1. Create user narrative (describe workflow)
Have user write a description of what they will be doing or have done, including:
* Timeline
* Processes involved in the project (analysis types)
* Transitions (e.g., from private to public, unpublished to published)
* Data types
* Which data need to be kept long term 
See examples under LINK

## 2. Collect description of Project/Data 
See descriptions at [Data-Soureces-Use-Cases] (https://github.com/identifier-services/IDservices_assessment/wiki/Data-Soureces-Use-Cases) for examples.
* Get description of project and data from contributor.
* Review and request any additional information needed to clarify.
* Save description to wiki.
* Contributor can edit the description directly on the wiki.

## 3. Map project to data model
Visually map the project-specific workflow. This can be done by the user and curator together.
* This should be done using VUE. Use the genomic-entities.vue (ADD LINK) file as a guide, but only include the entities you need.
* If the master file is missing entities, add them to your map, and file an issue requesting new entities
* Save final file as VUE and PDF.
* See [maize example] (https://github.com/identifier-services/IDservices_assessment/blob/master/docs/testcase_workflow_diagrams/Workflow_maize_tilefiles.pdf).
* Ramona to update master file as needed

## 4. Extract identifier requirements
This step maps instances of the project entities (e.g., data files, specimens, processes) to the workflow, specifies how many instances of each entity there are, and determines what kind of IDs are needed for each entity type.
* Use [entity_mapping_template.xlsx] (https://github.com/identifier-services/IDservices_assessment/blob/master/docs/test_case_mappings/entity_mapping_template.xlsx) spreadsheet to map test case to entities in the data model.
* **AI RAMONA:** Need to update Excel file to only have sheet 2. Make project metadata a separate file.
* Save template as casename_entities.xlsx in the same folder.
* Edit the Excel file to remove columns X and Y, save file as **casename_entities.csv** in same folder.

## 5. Collect project metadata
* Contributor provides project metadata on LINK.
* Contributor provides any other metadata as CSV files.
* Once portal is in place, metadata can be collected via the portal

## 6. Define development tasks

## 7. Technical implementation of tasks


## 8. Cooperation between data contributor and curators to accomplish tasks


## 9. Evaluation