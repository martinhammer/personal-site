+++
title = "What Tickbuddy is all about"
date = 2026-12-18T08:00:00Z

[taxonomies]
tags = ["projects", "tickbuddy"]
+++

This post is an attempt to write down some of my general thoughts on Tickbuddy. Why? This is what has guided me to build the product(s) so far, and continues to guide me in managing the future roadmap and developing further.

### What is Tickbuddy?
_**Tickbuddy is the daily habit and event tracker for Nextcloud.**_

It took me some time to craft this short and simple sentence. It captures as close as I can my idea of Tickbuddy in a few words, and each word has been chosen deliberately.

* **Tickbuddy**: the name was selected with thought and care. "Tick" is a core concept of logging and tracking; "buddy" captures the friendly, open, trustworthy nature of the product; and of course "Tickbuddy" is a nod to the original inspiration by [Tickmate](https://f-droid.org/en/packages/de.smasi.tickmate/).
* **daily**: the granularity of the log is one of the main design decisions. Daily is not likely to change. There are use cases for tracking "within the day" and recording the exact time, but Tickbuddy is not the right place for those. Mainly, I don't want to impose the obligation on the users to tick as soon as an event happens, nor overwhelm with complex UI and too much data. On the other hand, I have so far resisted the idea of implementing a track schedule/frequency, which would enable certain tracks only on specific days (e.g. _every second Thursday_, _every last Monday of the month_, etc.). One reason is to keep the app simple; but more fundamentally for me the idea of daily tracker means that it has to record the reality of what happened that day, not what should have happened.
* **habit**: Tickbuddy started primarily with the idea of personal habit tracking. This covers a significant portion of what I use it for, and it is also my sense from the user community.
* **event**: this captures the idea that Tickbuddy goes beyond habit tracking. Anything and everything that potentially happens on a roughly daily frequency can be logged. One such set of use cases are occurrences that are logged automatically, such as output from home automations, sensors, cron jobs, etc.
* **tracker** is what Tickbuddy is: a tool for logging and tracking specific things of interest that happen on a repeat basis.
* **Nextcloud** provides many important building blocks: backend and frontend frameworks and toolkits, user management and security, app deployment and management, etc. It is reasonably well known and well established within the open source and self hosting communities. Importantly, Nextcloud has its own app store, so the app discovery and distribution are taken care of. Nextcloud is far from perfect, but it is Tickbuddy's home.

### Some of the things that Tickbuddy is not
I have tried to make Tickbuddy as flexible as possible, and not second-guess the user. Having said that, I believe there are use cases which I think sit on the edge of what is possible with Tickbuddy. Whilst not being restrictive or patronising to the user, in my opinion there are other tools which are much suited and Tickbuddy does not really fit so well:

* Task manager / to-do list (such as Nextcloud Tasks etc.)
* Calendar / planner / schedule manager (e.g. Nextcloud Calendar etc.)
* Time tracker
* Journaling tool
* Alerting tool (i.e. "ping me when this happens")
* End-to-end personal health tracker
* Single-purpose tool for a very specific use case

### Does that mean \<insert favourite new feature\> will or won't be built?
I'm really happy when I can implement a feature requested by a user that aligns well with my thinking. There have already been quite a few: Android home screen widgets, track management in Tickdroid, notes, Choice track type, parts of goals, to name just a few examples. There have also been some feature requests where I pushed back, mainly because they didn't fit in with my thinking about Tickbuddy, which I tried to explain here.

I have a [backlog](https://tickbuddy.app/features#roadmap) of things that I definitely want to add in Tickbuddy, and also a longer list of potential ideas that I haven't decided on yet.

Do not hesitate to reach out and raise a feature request that would add value to you and especially if it aligns well with the vision outlined here!
