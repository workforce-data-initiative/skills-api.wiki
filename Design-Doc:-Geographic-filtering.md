Background
We wish to add geographic filtering across all Open Skills API endpoints, both those pertaining to jobs and to skills. We need to figure out a definition of relevance of a job or skill to any given geography, and how to display this relevance in the API and use it to perform filtering when needed.

What Exists Now
We do expose geographical information in the `/jobs/{id}` endpoint as of now, and it has a simple definition of job relevance.    
