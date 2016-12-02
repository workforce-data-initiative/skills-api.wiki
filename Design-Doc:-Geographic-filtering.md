## Background
We wish to add geographic filtering across all Open Skills API endpoints, both those pertaining to jobs and to skills. We need to figure out a definition of relevance of a job or skill to any given geography, and how to display this relevance in the API and use it to perform filtering when needed.

## What Exists Now
We do expose geographical information in the `/jobs/{id}` endpoint as of now, and it has a simple definition of job relevance, using Core-Based Statistical Area (CBSA) as the geography:

`# of occurrences of job title in geography / max # of occurrences of any job title in geography`

We don't expose this score directly in the API, but if a FIPS code is given, the job will only be returned if this score is greater than 0. So, in effect, only one job is required to pass this filter.

In the database, this is stored in the jobs_importance table:

`(quarter_id, geography_id, job_uuid, importance)`
(note: quarter_id is as of yet unused) 

## Next steps

If we don't wish to change this definition of job importance at this time, it should be applicable to all of the job-based endpoints:
* `/jobs` can optionally take a FIPs code, and paginate through all jobs that have a >0 importance score. I think this would make sense to order by geographic importance because there is nothing else to order by
* `/jobs/{id}/related_job` can optionally take a FIPS code, and paginate through only the related jobs that also have a >0 importance score. In the absence of other ordering (it looks like this is offloaded to the DB for now) maybe we can order by geographic importance here.
* `/jobs/autocomplete` can optionally take a FIPS code and only suggest autocompleted job titles if the job title has a >0 importance score.  In the absence of other ordering (it looks like this is offloaded to the DB for now) maybe we can order by geographic importance here.
* `/jobs/normalize` can optionally take a FIPS code and only suggest normalized job titles if the job title has a >0 importance score. ordering is interesting here, because the normalizer is giving its own score to order by, and is paginating from Elasticsearch. We would need to index the job importance scores into Elasticsearch if we want to incorporate that ordering. This probably isn't worth pursuing at the moment. 
* `/jobs/unusual_titles` can probably be skipped
* `/skills/related_jobs` can optionally take a FIPS code and paginate through only the related jobs that have a >0 importance score. We have an existing ordering here, as well. Although there is no technical problem with mixing the orderings as there is when Elasticsearch is involved, if we give the option to switch the sorting to geographical importance we probably want to look at a default threshold for the importance of the skill to the job.

Other notes:
* We can expose the geographic importance score in the returned job entry if a FIPS code is given.
* We can pick a threshold for job importance above 0 and use it.

This leaves the skill endpoints...