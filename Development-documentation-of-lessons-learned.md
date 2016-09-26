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
