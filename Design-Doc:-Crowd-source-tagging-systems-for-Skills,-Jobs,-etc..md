note: this needs to fleshed out, putting in core ideas for now

## Background:

* Having an open repository of ground truth labeled items, like skills or jobs or even relevancy would obviously benefit workforce research.
* Machine learning models can be used to boost and otherwise speed up this labeling process
* Inviting participants to an easily accessible task (labeling things) also enables anyone and everyone to contribute and participate to WDI work.

## Possible Design Goals
* Design a scalable robust system for taking an unlabeled corpora containing items of interest (such as skills or job titles) and safely presenting snippets to users for identification
* Designed to respect data partner privacy
* Reduce labeling load by leveraging machine learning techniques (e.g. Active Learning)

### Design: Data Sources for Skill Labelling 
* Use the following data partners that allow public access:

* USAJobs
* Virginia
* National Labor Exchange (NLX)
* ONET

### Design: Implementation
* First pass: Look into standing up NextML on a tiny EC instance
* First pass: Investigate streaming/out of core active learning algorithms (can't really store all of the data partner data on the active learner system)
* First pass: What simple user, result tests can we preform? Say, labelling N skills and see what it learns?
  * Definitely good to test small, since if we actually involve turkers, we will have to be responsive to any inquiries (one of the many unspoken rules of turking). 
  * Ideas for what to present to the user: sentences or phrases that 'we' think contain a skill (context is king). 
* Second pass: What tweaks/architecture redesigns are needed for the Workforce Data Initiative use case?


### Libraries of Interest
* Pool Based Active Learning: https://github.com/ntucllab/libact ?
* NextML, http://nextml.org/