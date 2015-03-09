
TREC 2015 Microblog Track: Real-Time Filtering Task Guideline
=============================================================

**DRAFT DRAFT DRAFT DRAFT DRAFT**

The goal of the real-time filtering task in the microblog track is to explore technologies for monitoring a stream of social media posts with respect to a user's interest profile. Note that the conception of an interest profile is different from a typical ad hoc query because there isn't an actual information need. Instead, the goal is for a system to push (i.e., recommend, suggest) *interesting* content to a user.

The notion of "what's interesting" can be better operationalized by considering two concrete task models:

**Scenario A: Push notifications on a mobile phone.** Content that is identified as interesting by a system based on the user's interest profile might be shown to the user as a notification on his or her mobile phone. The expectation is that such notifications are triggered a relatively short time after the content is generated. It is assumed that the notifications messages are relatively short.

**Scenario B: Periodic email digest.** Content that is identified as interesting by a system based on the user's interest profile might be aggregated into an email digest that is periodically sent to a user. It is assumed that each item of content is relatively short; one might think of these as "personalized headlines".

Since in both scenarios it is assumed that the content items delivered to the users are relatively short, "interestingness" can be operationalized as the degree to which the user would want to learn more about the content (e.g., read a longer story).

Evaluation Setup
----------------

In the real-time filtering task, the content items are tweets. The evaluation will occur over a period of approximately one week in the early summer of 2015 (exact time to be determined). Prior to the evaluation period, participants will be given *n* interest profiles (more details below). During the evaluation period, systems will "listen" to Twitter's live tweet sample stream and identify interesting tweets with respect to the users' interest profiles.

**NOTE:** This means that during the evaluation period, track participants *must* maintain a running system that continuously monitors the tweet sample stream. The track organizers will provide boilerplate code and reference baselines, but it is the responsibility of each individual team to run their systems (and coping with crashes, network glitches, power outages, etc.).

Each system will record interesting tweets that are identified with respect to each interest profile. This information will be stored in a plain text file (format details to be specified later), which will constitute a "run" that is uploaded to NIST servers for assessment after the evaluation period.

**Scenario A: Push notifications on a mobile phone.** A system for this scenario (a type A system) is allowed to return a maximum of 10 tweets per day. For each tweet, the system shall record the tweet id as well as the timestamp of when the push notification was putatively sent. The evaluation metric (more below) will penalize the gap between the tweet time and the notification time.

*Open question:* The 10 tweets per day limit is set to realistically model user fatigue in mobile push notifications. However, this has implications for evaluation reusability in terms of coverage of judgments (more later).

*Open question:* Do we model a particular time zone so that users are not "bothered" by push notifications in the middle of the night? Concrete proposal is that we assume east coast time in the United States (more precisely, EDT). Alternatively, we could just ignore time constraints.

**Scenario B: Periodic email digest.** A system for this scenario (a type B system) will identify a batch of 10 relevant tweets per day that are putatively delivered to the user. For simplicity, all tweets from 00:00:00 to 23:59:59 are valid candidates for delivery on the next day. Systems must not take more than 30 minutes to compute the set of tweets to deliver, i.e., all computations must be completed by 00:30:00 the next day.

*Open question:* Is the 30 minute limit too restrictive? Shall we just make it unlimited?

For both scenarios, systems will only consider tweets in English.

Evaluation Metrics
------------------

All tweets returned by systems in both scenarios will be pooled and each tweet will be judged by NIST assessors independently with respect to the user's interest profile. Each tweet will be assessed on a four point scale: spam/junk, not interesting, somewhat interesting, very interesting. These judgments will be interpreted as utility (gain), with spam/junk giving a score of zero, not interesting a score of one, somewhat interesting a score of two, and very interesting a score of three.

Non-English tweets will be marked as spam/junk by fiat. If a tweet contains a mixture of English and non-English content, discretion will be left to the assessor. As with previous TREC microblog evaluations, assessors will examine links embedded in Tweets, but will not explore any additional external content beyond those.

Evaluation of scenario A (mobile push notification): the score of each run will be the sum of the temporally-discounted gain of all tweets returned by the system for each interest profile, averaged over all interest profiles. The temporal penalty will be a linear function of the difference between the tweet time and the notification time (i.e., in the ideal case, an interesting tweet is pushed to the user as soon it is posted to Twitter).

Evaluation of scenario B (email digest): the score of each run will be the sum of the gain of all tweets returned by the system for each interest profile, averaged over all interest profiles. The metric does not include a temporal penalty, since in the user model all tweets are delivered at once (in an email). All tweets are treated as a set, so there is no ranked-based discounting either.

Specification of Interest Profiles
----------------------------------

This is currently the aspect of the evaluation that is least well specified. We have several ideas on how interest profiles might be operationalized:

**Idea 1:** A narrative (i.e., a paragraph of prose).

**Idea 2:** A set of queries from previous TREC Microblog tracks. One can treat this as a "query log" and take advantage of previous test collections for training.

**Idea 3:** A set of Twitter accounts representing content that the user is interested in. The downside here is a dependence on the Twitter interest graph, which is difficult to crawl due to limitations of the Twitter API. For this evaluation, we would like to place the emphasis on the textual content of the content stream (as opposed to graph features).

**Idea 4:** A set of tweets that exemplifies the types of content the user is interested in.

**Idea 5:** A combination of the above.

Unresolved Issues
-----------------

**Repeatability:** It is unclear how the evaluation could be made repeatable for participants that did not participate in the track. It would be possible for us (the organizers) can capture the entire content of the stream and develop an API that replays the stream, much in the same way that the search API was used in TREC 2013 and 2014. It is unclear, however, whether such an API would violate Twitter's terms of service, since the client of the API could simply save all tweets.

For TREC participants, they could save the contents of the stream for their own future use.

Another possible option is to publish the tweet ids (since the collection will be relatively small) so that users can download using the crawler from TREC 2011/2012.

**Reusability:** Even for participants that participated in the TREC evaluation (and have saved the entire stream), it is unclear if they will be able to run follow-up experiments, since each run returns a small number of tweets, and so the judgments are likely to be sparse (i.e., a post hoc run may retrieve many unjudged tweets).

One potential way to mitigate this issue is to allow systems in the email digest condition to return up to *k* (say 100) tweets and NIST will evaluate the pool as deeply as it can given available assessment resources.
