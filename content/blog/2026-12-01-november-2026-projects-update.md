+++
title = "November 2026 projects update"
date = 2026-12-01T08:00:00Z

[taxonomies]
tags = ["flightjournal","news", "projects", "tickbuddy", "travelmanager"]
+++


### Mobile web for Flight Journal and Travel Manager
After not getting much attention in October, [Flight Journal](https://github.com/martinhammer/flightjournal) and [Travel Manager](https://github.com/martinhammer/travelmanager) received more focus last month.

I have been thinking for some time about mobile clients for both these apps. But the effort and complexity for dedicated Android apps is pretty high, both initially and on an ongoing basis. So whilst not shelved for good, there are many other priorities in the meantime. Having said that, I am personally actively using both these apps and the utility of having  them on mobile phone is pretty high.

So as a quick solution I decided to ensure that both of them work well on the mobile browser. I am very pleased with the results, and I was happy to use them both during my November travels. Not only do both apps look good and are fully usable on mobile now, but Chrome offers to "install" the app and save it as an icon on the Android home screen and in the app menu. These installed web apps then open without the Chrome address bar and buttons, giving them a more app-like look and feel. This feature is called [Progressive Web App (PWA)](https://en.wikipedia.org/wiki/Progressive_web_app). This is the first time that I came across PWA, and I would say it delivers 80% of the value of a native app for 10% of the effort.

### Travel Manager enhancements
There were other significant updates in Travel Manager:

* Export and import: all of the data can now be exported into JSON and imported on another server. This allowed me to quickly replicate the already processed data from my local development environment to my production Nextcloud and get the real benefit of having all my bookings available on my mobile during my travels.  
* Processing of PDF attachments: a big piece of work was to design and implement text extraction from PDF attachments and then passing it along with the email to the model for processing. One of the main challenges was to find the library for the PDF processing; and I am very happy to recommend [prinsfrank/pdfparser](https://github.com/PrinsFrank/pdfparser) which is an active project, already giving much better results than the default library that ships with Nextcloud.
* Duplicate detection logic: the work on PDF attachments surfaced an issue with false-positive duplicates. In a particular example, return airport bus tickets on the same email with the same order number were incorrectly identified as a duplicates. The rule was tweaked to resolve the specific case; deep down I feel this is not the end of the story yet by some distance.
* Refresh button now appears on all four views; and this is especially useful in the Progressive Web App scenario, which otherwise needs the user to open a menu to refresh the screen.
* Roadmap brainstorming: rather than picking up new features on ad-hoc basis, I have created a backlog that can be prioritised and is split into "Now", "Next", "Later" buckets. 

### Code reviews using Grok Build
As an experiment I used Grok Build (with Grok 4.7 on high effort) to do an in-depth code review on Travel Manager. Considering the somewhat haphazard evolution and stop-start development of Travel Manager, the results were not as bad as I feared (five issues classified as high, ten medium, another ten low). The code review report was then passed to Claude Code (Opus 5.5) for validation and acceptance. There was one round of back-and-forth: Claude Code pushed back (fully or partially) on around five of the findings, which was accepted by the Grok reviewer and the report was updated accordingly. In Claude Code the issues were then batched up based on which file or functionality they touched, and fixes were implemented.

This was a useful exercise in a practical sense (measurable improvement of the code quality and an increased peace of mind), and also interesting from the point of view of development process and interaction between different tools and models. It was my first exposure to Grok and what particularly impressed me was that the report quoted CWEs, RFCs, Nextcloud and PHP manuals extensively to support its findings.

Flight Journal and Tickbuddy went through the same  process, with similar results (Flight Journal: one high, ten medium, ten low; Tickbuddy: one high, ten medium, less than ten low).

### Tickbuddy and friends
Second half of the month saw releases for the Tickbuddy ecosystem, with two important features from the [roadmap](https://tickbuddy.app/features#roadmap).

First, public links which facilitate simple integration with scripts and automations. Feel free to check out this [dedicated blog post](@/blog/2026-11-24-introducing-tickbuddy-public-links-aka-ping-urls.md) for details

The second release was a major milestone for Tickbuddy and all clients, released in a coordinated fashion on the same day. For the first time, new track types have been introduced beyond Yes/No and Counter: namely Number and Choice. 

Number is a numeric entry, optionally with decimal points and which can optionally be negative. Think *weight*, *temperature*, *data volume* kind of statistics. 

Choice is a selection from a list of values, defined by the users for the track. This was requested as a feature by an end user. Example use cases would be to track *mood*, *health of a plant*, *type of exercise* etc.

| Date | Release | Highlights |
|---|---|---|
| 2026/11/17 | Tickbuddy 3.1.0 | Public links |
| 2026/11/22 | Tickbuddy 3.2.0<br>Tickdroid 1.6.0<br>Tickcli 0.2<br>TickLLMe 0.2 | Number and Choice track types |
| 2026/11/23 | Tickdroid 1.6.1 | Dependency fix for F-Droid reproducible build issues<br>(no code change) |
| 2026/11/28 | Tickbuddy 3.2.1 | Bug fixes |

### Other updates
* Documentation has been published on [the Tickbuddy site](https://tickbuddy.app/docs), as a starting point covering the Tickbuddy API, and Tickcli and TickLLMe "man pages".
* I have spent a good amount of TAT (time, attention & tokens) on restructuring my repos that Claude Code works on to follow best practices. The main tangible outcome is the change of [nextcloud-guides](https://github.com/martinhammer/nextcloud-guides) from a collection of ad-hoc notes into a Claude Code plugin with specific skills used across my various Nextcloud projects.
* [fnlock-monitor](https://github.com/martinhammer/fnlock-monitor) is a Gnome extension to show the status of function lock on Asus Zenbook S14 laptop. Small solution to fix a personal need on my laptop (the status of the fn lock is otherwise not visible).

### Looking ahead
My ambition is to publish [Flight Journal](https://github.com/martinhammer/flightjournal) and [Travel Manager](https://github.com/martinhammer/travelmanager) on the Nextcloud app store. The mobile web, features implementation, and the code review exercise were steps in that direction. It remains to be seen if the submission can happen in December.

The implementation of Tickbuddy [roadmap](https://tickbuddy.app/features#roadmap) will continue, with many important and exciting features in the pipeline. Goal setting and tracking is looming particularly large, with the time to set new year's resolutions almost here, and also based on end user requests.
