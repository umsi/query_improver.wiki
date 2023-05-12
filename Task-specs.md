# Getting started
* Create your own fork of the repo
* Look at the other documentation in this [Wiki](https://github.com/umsi/query_improver/wiki)
* We will use Git functions (like [Issues](https://github.com/umsi/query_improver/issues) and the [Project](https://github.com/umsi/query_improver/projects) tools) to keep track of tasks, progress, issues, etc. Please make sure you understand how these functions work.

## Visualization of query improvement process
(TKTK insert correct mockup)
<img width="1181" alt="Simplified Version build 3 (2022-11-21)" src="https://github.com/umsi/query_improver/assets/48259275/aadebf52-36f7-44d1-b317-2914c89efe92">

## Here are the interactions we want to enable through this interface:
* Create query
* Improve query
* (Background) Run query
* See query results
* Label some of the results
* Repeat any of these processes
* etc.

# Task

## Steps for this task
* Get an understanding of the overall plan of the query improvement process, based on our [visualization](https://github.com/umsi/query_improver/wiki/Task-specs#visualization-of-query-improvement-process)
* next step
* etc.


TKTK FOR CSMR: Add additional text to go with the visual mockup explaining content and interactions


## Running queries
For this task, we won’t need a backend. Instead, use nextJS or something similar in the following way:
* Run queries directly against the reddit API
  * For displaying any Reddit comment, use the [oEmbed](https://github.com/reddit-archive/reddit/wiki/oEmbed)
  * See below for other [useful Reddit links](https://github.com/umsi/query_improver/wiki/Task-specs#useful-reddit-urls)
* nextJS can act as a server to do the oAuth stuff that is necessary
* Save query results in a local front-end cache for the duration of the session
* Don’t worry about saving any results between sessions because the demo restarts whenever you do a new session



# Useful Reddit URLs
* https://www.reddit.com/wiki/search/
* https://www.reddit.com/dev/api/#GET_search
