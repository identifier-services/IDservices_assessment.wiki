Developers and PIs - Please use this page to record the development process from a research perspective. Specifically, what decisions did you make along the way and why. This can be formal or informal, but it is crucial to capture the information WHILE decisions are being made. Don't be shy! 

Please enter content under the appropriate sections below, and create your own sub-sections for specific content. Feel free to make new sections if those below don't fit.

# Data Model
## Model simplification
The original model separated processes, data (information content entities), material entities, and projects, which we still have, but had objects for each kind of process or data. Over time this was simplified, so that we now have a much simpler models with processes that have inputs and outputs, all of which are part of a project.

## Datasets
We needed to add a new object to the model for "dataset". A dataset is a subclass of data which may contain a single data file or multiple files. 

A dataset only contains files, and all files must be part of the same project.

# Web Portal

# Agave API
## Issue 1: Count of metadata
When bulk of metadata registered in the agave system, it is hard to get the count or other aggregate measures over a large set of metadata. Agave provides search/query on metadata but no existing aggregate functions. In the case of user of portal searching a set of metadata, the number of returned results might exceed the limitation (by default 100). But we don't know if it is exactly 100 or greater than 100. 

Workaround: Using Agave CLI, pagination by using combination of -o and -l can get the count of a search. Agavepy should have similar parameter setup.

## Issue 2: Navigate/Search in viewing large number of metadata
Once bulk specimens/probes have been registered in the agave system, we need a new front-end interface for users to access the registered metadata. The original tree structure hierarchy would not look so nice when there are tons of metadata under a particular project. 

Thoughts: Since we don't have to provide a whole list of metadata, a search interface might be helpful to locate a specific metadata. Based on Issue1, returning a whole list of metadata can be cost.

