This section of the wiki provides an overview of our end-to-end project management lifecycle, from customer feedback all the way to shipping features!

There are several distinct stages of the entire process.

# Feedback

![image](https://user-images.githubusercontent.com/13246069/59316431-51063600-8c73-11e9-9c22-263bc0b38490.png)

Feedback from customers comes in continuously from multiple sources. We have meetings with customers, we receive emails from customers, customers post on GitHub or StackOverflow, etc...

We aggregate all of this feedback into **productboard**. Our productboard is a private tool not open to the public (since meeting notes and feedback from customers may have private data). We link this feedback up to **requests** within productboard so that we can always view how many requests a feature has.

![image](https://cdn-images-1.medium.com/max/1750/1*r7g_SU6SyBF4q0SoOiIROQ.gif)

![image](https://user-images.githubusercontent.com/13246069/59316510-c40fac80-8c73-11e9-846d-5fba37d87a0c.png)


# Planning and shipping a release

While the feedback stage happens continuously (including during the planning stage), planning and shipping happens in more of a waterfall sequence.

| PM or dev | Tool used | Task |
|--|--|--|
| PM | <img src="https://user-images.githubusercontent.com/13246069/59316693-9bd47d80-8c74-11e9-82c6-664c9c996c5f.png" width="40"/> | 💡 **Decide which requests should be in the upcoming release**. Through various criteria, like number of customer requests, priorities from customers, rough guestimates of the work involved, and more, the PMs decide which features should tentatively be part of the next release. |
| PM | <img src="https://user-images.githubusercontent.com/13246069/59316693-9bd47d80-8c74-11e9-82c6-664c9c996c5f.png" width="40"/> | 📩 **Push the requests to GitHub**. Using the GitHub integration of productboard, PMs push the list of requests to GitHub, which creates issues for each request. |
| PM/dev | <img src="https://user-images.githubusercontent.com/13246069/59316822-346afd80-8c75-11e9-8266-6e8910f432ea.png" width="40"/> | 💍 **Start writing proposals for the requests**. Either the PMs or devs can start writing proposals for the requests in GitHub. The proposal is meant to be a high level description of how we think we'll solve the problem. It's not a full spec just yet, but it should paint a broad picture. |
| PM | <img src="https://user-images.githubusercontent.com/13246069/59316693-9bd47d80-8c74-11e9-82c6-664c9c996c5f.png" width="40"/> | 👌 **Pre-review proposals with customers**. Reach back out to the customers that asked for the features and validate that our proposal meets their needs. |
| PM/dev | <img src="https://user-images.githubusercontent.com/13246069/59316822-346afd80-8c75-11e9-8266-6e8910f432ea.png" width="40"/> | 👓 **Review finished proposals**. Once a proposal is finished, it's ready to review. The reviewing team will include PM and dev and any key stakeholders in the feature. The review is meant to cover the feature at a high level, deciding whether this is indeed the right direction to continue. |
| Dev | <img src="https://user-images.githubusercontent.com/13246069/59316822-346afd80-8c75-11e9-8266-6e8910f432ea.png" width="40"/> | 📝 **Start writing dev spec**. The dev can now start writing a dev spec for the feature. The dev spec should be authored in the `specs` folder, combined with the PM schema spec. |
| PM/dev | <img src="https://user-images.githubusercontent.com/13246069/59316822-346afd80-8c75-11e9-8266-6e8910f432ea.png" width="40"/> | ✍ **Start writing PM spec**. The PM (or dev) can also simultaneously start writing the PM schema spec, which should be authored in the `specs` folder. |
| Dev | <img src="https://user-images.githubusercontent.com/13246069/59316822-346afd80-8c75-11e9-8266-6e8910f432ea.png" width="40"/> | ⌚ **Provide estimates**. The dev should be able to provide estimates for how long the feature will take.
| PM | <img src="https://user-images.githubusercontent.com/13246069/59316693-9bd47d80-8c74-11e9-82c6-664c9c996c5f.png" width="40"/> | 🔄 **Revise the list of features**. With the new information about estimates and growing clarity of dev capacity, we might cut or re-prioritize some features. |
| PM/dev | <img src="https://user-images.githubusercontent.com/13246069/59316822-346afd80-8c75-11e9-8266-6e8910f432ea.png" width="40"/> | 👀 **Review final PM/dev specs**. After the specs have been completed, they must be reviewed with a team consisting of PM, dev, and key stakeholders. |
| Dev | <img src="https://user-images.githubusercontent.com/13246069/59316822-346afd80-8c75-11e9-8266-6e8910f432ea.png" width="40"/> | 💻 **Code the feature!** |
| Dev/PM | <img src="https://user-images.githubusercontent.com/13246069/59316822-346afd80-8c75-11e9-8266-6e8910f432ea.png" width="40"/> | 🚀 **Release the release** |
| PM | <img src="https://user-images.githubusercontent.com/13246069/59316693-9bd47d80-8c74-11e9-82c6-664c9c996c5f.png" width="40"/> | 😍 **Notify customers**. Tell the customers that asked for these features that they shipped! |