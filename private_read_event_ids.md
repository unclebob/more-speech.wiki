# `private/read-event-ids`

This file keeps track of all the messages you have read.  You should initialize it as follows:

	#{}

In clojure, that is an empty set.  `more-speech` continuously updates this file as you read messages so it can display unread messages in **bold**.  