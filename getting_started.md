# Getting Started
 * Edit the `project.clj` file.  Find the `:java-cmd` line and change the path to your Java 17 implementation.  You may be able to delete this line if you have java17 normally installed.
 * To run the tests: `lein spec`
 * To run the tests with an auto-runner: `lein spec -a`
>_The tests may fail for locale reasons.  Right now they expect the time zone to be Central time._

You can run the tests without doing the setup.
## Setup
Before you run `more-speech` you need to set a few things up.  There are currently 5 files that need to be in place.  They should be located in the `private` directory.

 * [[private/keys|private_keys]] Your personal profile.
 * [[private/nicknames|private_nicknames]] User nicknames.
 * [[private/read-event-ids|private_read_event_ids]] Ids of messages you've read.
 * [[private/relays|private_relays]] The nostr relays you read from and write to.
 * [[private/tabs|private_tabs]] The tabs you want, and the filters they employ.

## Running `more-speech`
Once you have created all the setup files, then you can run `more-speech` with `lein run`.  