note: this needs to fleshed out, putting in core ideas for now

## Background:

* Having an open repository of ground truth labeled items, like skills or jobs or even relevancy would obviously benefit workforce research.
* Machine learning models can be used to boost and otherwise speed up this labeling process
* Inviting participants to an easily accessible task (labeling things) also enables anyone and everyone to contribute and participate to WDI work.

## Possible Design Goals
* Design a scalable robust system for taking an unlabeled corpora containing items of interest (such as skills or job titles) and safely presenting snippets to users for identification
* Designed to respect data partner privacy
* Reduce labeling load by leveraging machine learning techniques (e.g. Active Learning)

### Design: Open problems
* Are there ways to share data partner data openly that still respect privacy? (snippets)
* If not are there data sources of open job content that we can use (USAJobs, etc)
* Who do we get to label data? 
* What steps do we take to insure the quality/veracity of the data?
* When do we know that we're done (striking a balance between completeness & pragmatism)?

### Design: Implementation
* Design for load, uses probably fragile researchy python libraries
* Pool Based Active Learning: https://github.com/ntucllab/libact ?
* NextML, http://nextml.org/