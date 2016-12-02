## Background
We wish to add geographic filtering across all Open Skills API endpoints, both those pertaining to jobs and to skills. We need to figure out a definition of relevance of a job or skill to any given geography, and how to display this relevance in the API and use it to perform filtering when needed.

## What Exists Now
We do expose geographical information in the `/jobs/{id}` endpoint as of now, and it has a simple definition of job relevance, using Core-Based Statistical Area (CBSA) as the geography:

`# of occurrences of job title in geography / max # of occurrences of any job title in geography`

We don't expose this score directly in the API, but if a FIPS code is given, the job will only be returned if this score is greater than 0. So, in effect, only one job is required to pass this filter.

In the database, this is stored in the jobs_importance table:
`(quarter_id, geography_id, job_uuid, importance)`
(note: quarter_id is as of yet unused) 



We can use