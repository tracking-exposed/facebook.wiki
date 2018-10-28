

A researcher can be an individual or a group of individual, who has installed the fbTREX browser extension (for [Firefox](https://addons.mozilla.org/en-US/firefox/addon/facebook-tracking-exposed/), for [Chrome](https://chrome.google.com/webstore/detail/trackingexposed-investiga/fnknflppefckhjhecbfigfhlcbmcnmmi)).

# Browser configuration
If you want to download your data, I suggest you mark your contribution as part of a research program. From the browser extension, click on the icon, mark your browser as "participate in a control group" and make up a sequence of characters only you can know.

This is called GroupCodeName, you should share the same GroupCodeName among all the participant. If you are testing this feature all by yourself, just don't share the CodeName

![On the browser extension you should write secret codename in the  "study group"](https://user-images.githubusercontent.com/89555/45584512-09fe3680-b8d5-11e8-8807-c7dbaa095ff4.png)

# Privacy
Note, these URLs are accessible to anyone participating in the research group. We built this feature to simplify the collaboration among researchers who are using multiple profiles to perform the algorithmic test. 

If you are using real people profiles to do this, inform them about this functionality. 


# Download the data

The data collected is described in our [privacy assessment](https://facebook.tracking.exposed/privacy-statement). It records the public post appearing on your timeline.

You need to know the GroupCodeName to download the data in JSON format. With that, you can access two special URLs. 

## Statistics

Statistics are useful to understand how the collection is doing. How much evidence (or impressions) have been collected, and the sources present in their timelines, and a few other stats. In the next months, this should be a researcher dashboard on the website.

https://facebook.tracking.exposed/api/v1/research/stats/I:$GroupCodeName

## Data

https://facebook.tracking.exposed/api/v1/research/data/I:$GroupCodeName

