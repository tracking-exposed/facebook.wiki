After two years of [beta phase](https://facebook.tracking.exposed/beta) in this page we analyze the code line by line, to assess how to engineer the next rewriting of code. This page describes **what** the function does, and what **would** do in the future. The code analyzed has been tagged as [last beta release](https://github.com/tracking-exposed/facebook/tree/last)

`lib/accesslog.js`

### what
* create an {} to save an interaction with the webpage
* append to the DB

### would (be removed)
* we should use nginx logging system and ecosystem to offer us better analytics.
* we should anonymize the log at nginx level  

`lib/alarm.js`

### what
* this experiment was used to record application and system issues and to raise them to the admin attention

### would (be replaced)
* we should use https://www.npmjs.com/package/winston to manage log messages and to talk with ELK 

`lib/analysis.js`

This file includes **three discontinued functions** used to research some of the _realityCheck_ functionalities.

### [estimateUserPresence] what
* called by /api/v1/user/presence/$consideredPostsNumber/$userId/[d3|json]
* discontinued because userId should not be used anymore in API call
* the experience here should be throw away (`timelineToPresence` function is an awful hack of data manipulation. it spread timeline.startTime in chunks of 5 minutes, questions updated on #52)

### [estimateUserPresence] would
* be replaced with https://github.com/tracking-exposed/facebook/issues/52 

### [absolutePostList] what
* called by /api/v1/user/absolute/$consideredPostsNumber/$userId/[d3|json]
* it is broken, the `postInAnalysis` core function reads on timeline when it should be htmls.

### [absolutePostList] would
* not work anymore, if the user is not providing a verified collection of 100% of the post from a specific page. This can't be addressed in the 1.0 MVP.

### [feedDistortion] what
* it is broken, the `postInAnalysis` core function reads on timeline when it should be htmls.

### [feedDistortion] would
* Nothing should be saved by this experiment, it was intended to show how the timeline is not chronological. This can be a nice visualization when the timeline gets re-play to the user but would be done visualization side.

`lib/c3convertors.js`

This file contains helper to convert the list of JSON objects in the data format readable by c3. These functions could be implemented on the client side.

### what
* three different functions heavily tuned around https://c3js.org/ format
* they are useful and can be reused

### would
* experiments c3 updating mechanism, experiment how it scales on mobile and desktop
* express more clear research question and exploration methods around the graphs
* find how to save the generated SVG on a file
* extend the client-side functions in `sections/webscripts/stats.js`

`lib/htmlunit.js`

### what
* a call to retrived a post unit (html and metadata) used in the revision page. 
* the revision page should be improved as UX, but the concept of retrive the full content of a html.id if you know the ID should remain the same 

### would
* not change from the backend, only get updated with the new format. if HTML start to be stored outside of the DB, this would be a CPU intensive operation which retrieves the snippet. If the HTML is compressed, here get decompressed (if this operation it is not transparently handled by the DB, which I heard is possible #93)

`lib/integration.js`
### what
* this API has been implemented to export only the snippet of text to this experimental base of code: [tracking-exposed](https://github.com/tracking-exposed/tracking-exposed)
* this snipped extract an anonymized and reduce set of the posts (all the posts containing text)
* this logic should be applied to do the semantic analysis

### would

`lib/mongo.js`
### what
### would

`lib/onboarding.js`
### what
### would

`lib/opendata.js`
### what
### would

`lib/params.js`
### what
### would

`lib/parser.js`
### what
### would

`lib/performa.js`
### what
### would

`lib/personal.js`
### what
### would

`lib/realitymeter.js`
### what
### would

`lib/reducer1.js`
### what
### would

`lib/research.js`
### what
### would

`lib/saveCSV.js`
### what
### would

`lib/selector.js`
### what
### would

`lib/staticpages.js`
### what
### would

`lib/stats.js`
### what
### would

`lib/tagId.js`
### what
### would


`lib/timeutils.js`
### what
### would

`lib/utils.js`
### what
### would

`lib/various.js`
### what
### would

`lib/version1.js`
### what
### would
