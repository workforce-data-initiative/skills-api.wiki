## Background:

A given set of skills are more relevant or less relevant for a given job and context. For example, the skill `walking` is relevant to both a `Crossing Guard` and an `Olympic speed walker` but it is a much more important skill for being a successful `Olympic speed walker`. Here the notion of importance spans the dimension of relevance, where less important skills are less relevant and more important skills are more relevant. Note that ONET captures, in addition to importance, the notion of `level`, which is the degree of mastery required. The notion of importance here does not claim to capture 'level'. It's up for discussion if we should or not.

Under the Skills API, users retrieving a list of skills for a given occupation and/or context (like geographical) need to have a way of ordering the results. Ordering results helps users quickly determine what collection of skills is most important for their purpose.

Additionally, users will typically want a _hint_ as to why a skill is relevant. Skills may be particularly unique to an occupation, may be hard to master and therefore highly economically valued or even have an affinity to a geographic area. Examples include: `dental cleaning` for dental occupations as being unique, `Intel x64 Assembly` as being particularly hard to master and even `elevator repair` as being more concentrated in large metropolitan areas versus rural villages.

Many users want to understand skills in terms of their local geography, so assessing relevance within a geographical context is important as well.

## Possible Design Goals
In short, a jumping off pint for goals of skill relevance include:
* Rank ordering a list of skills according to importance
* Hinting at why a skill is important (geography, uniqueness, challenging)
* Imposing a context on skills relevance: geographical region, uniqueness within occupations, challenging/hard-to-learn

## Design
This is a rough sketch of possible approaches to meeting the goals
* Geographic relevance: frequency of skill occurrence within Metropolitan Statistical Area (MSA), interested in outliers: very high and very low frequency skill occurrences
See: [Jobs Design Doc: Skill Relevance](https://github.com/workforce-data-initiative/skills-api/wiki/Design-Doc:-Geographic-filtering#skill-endpoints) for an intersection between Jobs and Skill relevance 
* Occupational relevance: criticality to an occupation, centrality measure of skill clusters
* Challengingness/hard-to-learn: level of education, effort required to obtain minimal competence in skill, education level of those holding this skill