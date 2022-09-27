This is a list of stories that I'd like to see implemented in `more-speech`.  Feel free post issues recommending others.
 * Add keyboard shortcuts.
 * Keep track of relay behavior.  Which one's ping, how many disconnects, how many bad messages, etc.  
 * Ability to mark a tab as permanent, and save all events in a special tab file (or just permanent event file) which is read in on startup. 
 * Ability to save an event, making it permanent.  Save in permanent-event file and read on startup.  
 * Purge relays that have repeatedly failed connecting.
 * when using @<hex id> it would be good to differentiate between users and events.  Right now they are considered to be users, and profiles are added for them.  We could tell if they were events by looking in the event map.  Then we'd use e tags instead of p tags for them.
 * Saved events, in a 'saved' tab.  
 * Implement un-trust.
 * Show list of trusted users.
 * Move other config variables to user-configuration: e.g. days-to-read.
 * Add relays from all sources of relay recommendations, e.g. contact lists and other events.
 * In `article-tree/should-add-event?` explicit selection of an event should override generic blocking of an event.  e.g. if some id is specifically selected, then a regular expression match should not block it.
 * Add regular expression matching to the `selected` and `blocked` sections of tabs.  The regular expression should be applied to the profile name of the sending user.  (e.g. #"tostr_.*")
 * Allow selection and copy in `get info` window when right clicking an article in the article tree.
 * Add search in article tree window.
 * Attempt to reopen relays when they close or issue errors.  Disable them after 3 retries and don't allow messages to be sent to them.  
 * Allow formatting of articles using markdown.
 * Search function searches profiles, messages, subjects, nicknames, pubkeys, ids, tags, etc.  
 * When a relay closes, note it in the relays structure, and attempt to reopen.
 * Make "include-reply" an option of some kind.
 * Reformat the article info panel, and allow it to resize without killing the fields if they get too small.
 * Print out/pop up envelope errors like "NOTICE" and "EOSE", etc.  
 * Design the UI for kind 7 "Like" and then implement.  
 * Need to show tab filters using nicknames and event abbreviations, probably by right clicking the tab and selecting `info` or something.
 * Open whole thread instead of one folder at a time.  At least an option.
 * Allow users to click on R and W checkboxes for relays.  Manual restart to activate those changes.
 * When relay RW flags are changed, automatically close and reopen that relay.
 * When relays are added, display them.
 * We'll probably need a way to prune the `read-event-ids` list after awhile...
 * Right click on Author in the article window, to add the author to the `:selected` or `:blocked` field of a tab.  This is probably some kind of hierarchical menu, or maybe a dialog box.
 * Right click on the id of an article in the article window to add the article id to the :selected or :blocked field of a tab.  Put up a warning if the article is not at the root of a thread; but allow it if the user clicks OK. 
 * Are there other queries that could be built into tabs?
 * Implement NIP-08 mentions of events by allowing the user to right click on an event in the header tree and select "insert reference" from a popup menu -- or something like that.
 * Right click on event in header tree and select "display in new window" and then display that event in a floating window.  Or something like that.
 * Improve the usage of sdefs in the code.  Right now they are only partially written, and are never checked except in some tests.
 * Clean up or replace the Java Schnorr library.
 * The threading in the header tree needs rethinking.  Probably we want to restrict events to no more than two appearances in the tree.  One at the leaf of the tree (without the folder icon) and if it is a reply, then once in the thread of the root of that reply.   Right now events appear at every level within the reply chain.  (let the reader understand.)

## Bugs
 * Tab menu actions that relaunch will crash if done while messages are being read in from files.  (I think).   

## Ideas to Ponder
 * a permanent "trusted" tab, which contains all trusted users and cannot be modified or deleted.

## Done
 * `27 Sep 2022` When reading in saved events the functions `load-events` and `events/add-event` strip off all but the first relay.  Fix this.
 * `20 Sep 2022` Right click on article to send DM to author.
 * `20 Sep 2022` Add font-size to config.
 * `19 Sep 2022` Added encrypted Direct Messages NIP-04.
 * `17 Aug 2022` Send pings to relays every 30s.
 * `16 Aug 2022` Sanity check the relay urls. No localhost, no malformed urls, etc. 
 * `15 Aug 2022` Fix issue 18, NPE when clicking reply when no event is selected.
 * `14 Aug 2022` Some way to use @ with raw pubkeys.
 * `14 Aug 2022` Protect against malformed tags (e.g. :OPENPGP:
 * `10 Aug 2022` The menu that adds an article to a tab should add the root, not the article id.
 * `09 Aug 2022` use trusted names in @ and #[] processing.
 * `05 Aug 2022` Thanks @koonopek! Right clicking an id in the article info panel should pop up a menu with `Copy to Clipboard`.
 * `04 Aug 2022` Show second level trusted users.  (users trusted by users I trust).  "someguy<-someguyITrust"
 * `03 Aug 2022` Added web-of-trust.  Read-in kind-3, display untrusted in parents.  Right click to trust.
 * `31 July 2022` :import-metadata options in the user-configuration file to read in all kind-0 messages.   
 * `30 July 2022` Added :export-user-profile group to user-configuration to allow the user to specify the number of days between sending profile metadata.  Also made sure that profile metadata will be sent if the keys file is modified.
 * `30 July 2022` Migration 8, a new 'configuration' file that gets read in when more-speech starts and that are used for infrequently changed user options.
 * `28 July 2022` Right click on article in article tree brings up menu for selecting and blocking authors and articles in tabs.
 * `28 July 2022` Implement some convenient way to add new tabs, and delete old tabs.
 * `28 July 2022` Change name of tab.
 * `23 July 2022` `events/fix-name` don't save the shortened name in the profile, only shorten the name when displaying it.  Ugh.
 * `23-July 2022` generate pubkey once, after that trust the pubkey that's in the keys file.  Don't generate it again.  
 * `23-July 2022` When a profile arrives, check usernames against others, and add a disambiguator number e.g. -1 or something.
 * `20-July 2022` Message file is broken up into daily files.  `config/days-to-read` tells us now many days to read on startup.  Only changed days are written upon close.
 * `17 July 2022` FIXED: Sometimes when you hit the `reply` button, the article it loads into the reply window is not the article being displayed in the article window.  I presume it is loading a previously selected article.  This may have something to do with the `back` button.
 * `16 July 2022` Migration 6.  Changed tabs file to tab-list and refactored all code to conform.
 * `10 July 2022` by @sathwikmatsa Implement clickable links in the article window.  i.e. when an event contains a link, the user should be able to click it.
 * `05 July 2022` Migration 5. Replace nicknames with profiles.
 * `17 June 2022` The 'selected' ids in the tabs file should also select for 'p' tags.
 * `17 June 2022` Save events to messages/message-file.  Read in at startup.  Set subscription time to just before last old message.
 * `16 June 2022` Word wrap the edit window.
 * `12 June 2022` Add who and when to the content of a reply.  
 * `08 June 2022` Don't wrap lines that begin with >, in order to preserve the structure of a reply.
 * `07 June 2022` Create migration 1->2, fix names in the nicknames file to match the length and character constraints.
 * `06 June 2022` Create the first migration 0->1, which automatically build the private directory, generates keys and a temporary user name.
 * `06 June 2022` Ensure :all tab is present.
 * `06 June 2022` Added the migration framework.
 * `05 June 2022` Implement NIP-08 to handle mentions of users.  Use the @xxx syntax to mean a mention of a user.  
 * `04 June 2022` Got incoming #[n] mentions working for 'p' tags.  NIP-08.  They are replaced with @nickname or @id:nnnn.
 * `03 June 2022` Check the signatures of incoming messages.  This is commented out right now because it is slow.  A better Schnorr library may be necessary.
 * `30 May 2022` We need a 'back' button.  So after clicking on citing or root a few times you can go back.  That shouldn't be hard.  `<grin>` Actually it was a nightmare.  
 * `28 May 2022` Need a way to see the debug details of an event.  Right click on event -> show-details??  Something like that. 
 * `31 May 2022` Gather new relays from "e" and "p" tags and add them to the relays list, with R and W set to false.  Save the relays list upon shutdown.






