# Getting started
* Create your own fork of the repo
* Look at the other documentation in this [Wiki](https://github.com/umsi/query_improver/wiki)

# Task
Get an understanding of the overall plan of the task, based on this visualization:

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

## Running queries
For this task, we won’t need a backend. Instead, use nextJS or something similar in the following way:
* Run queries directly against the reddit API.
  * For displaying any Reddit comment, use the [oEmbed](https://github.com/reddit-archive/reddit/wiki/oEmbed)
* nextJS can act as a server to do the oAuth stuff that’s necessary.
* Save query results in a local front-end cache for the duration of the session.
* Don’t worry about saving any results between sessions. The demo restarts whenever you do a new session.



Add additional text to go with the visual mockup explaining content and interactions

## Useful Reddit URLs
* https://www.reddit.com/wiki/search/
* https://www.reddit.com/dev/api/#GET_search
