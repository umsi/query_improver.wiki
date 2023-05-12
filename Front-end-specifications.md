Here, we will lay out the front-end specs for the Query Generation 

* Visual mockup
* Description of interactions
* For the MVP, we don’t need a backend. Instead, use nextJS or something similar, in the following way:
  * Run queries directly against the reddit API.
  * nextJS can act as a server to do the oAuth stuff that’s necessary.
  * Save query results in a local front-end cache for the duration of the session.
  * Don’t worry about saving any results between sessions. The demo restarts whenever you do a new session.
* Text to go with the visual mockup explaining content and interactions

We can attach visual mockup files directly to this page.

For example:
<img width="1181" alt="Simplified Version build 3 (2022-11-21)" src="https://github.com/umsi/query_improver/assets/48259275/aadebf52-36f7-44d1-b317-2914c89efe92">

* For displaying any Reddit comment, use the [oEmbed](https://github.com/reddit-archive/reddit/wiki/oEmbed)

## Useful Reddit URLs
* https://www.reddit.com/wiki/search/
* https://www.reddit.com/dev/api/#GET_search
