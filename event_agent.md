# Event Agent

The `event-agent` is contained within the [[ui-context|architecture]].  I made it an agent because I thought I'd need more thread protection than an `atom` offers.  I'm not so sure I was right.  I've already had to put an `await` in parts of the code to wait for the agent to get resolved.  So it may be best to turn this into an atom at some point.

Check out the s/defs in the `more-speech.nostr.events` module.

The `event-agent` contains:

    {
      :chronological-text-events []
      :text-event-map {}
      :nicknames {}
      :keys {}
      :read-event-ids #{}
      :tabs {}
      :event-history []
      :back-count 0
    }

 * **:chronological-text-events** I don't use this anymore, and I should probably get rid of it; but it just seems so useful.  It was used in an older version before I switched to using Swing.  It contains a list of all the event ids in chronological (or perhaps reverse chronological) order.  
 * **:text-event-map** A map that relates an id to its event.  The event has been translated from the JSON format into Clojure format.  
 * **:keys**, **:read-event-ids**, **:nicknames**, and **:tabs** simply hold the [[setup|getting_started]] files that are read in when the application starts.
 * **:event-history** contains a vector of all the events that have been selected in this session.  The selections are tuples of `[tab-name id]`.  
 * **:back-count** The cumulative number of times the user has used the back and forward functions.  It is the position from the end of the event-history that is currently being displayed.