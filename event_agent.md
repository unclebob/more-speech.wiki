# Event Agent

The `event-agent` is contained within the [[ui-context|architecture]].  I made it an agent because I needed to serialize the functions that update it.  Specifically the call to `process-event` in the `protocol` module.  That call can be made concurrently on many different threads.  If `event-agent` was an atom, then the `swap!` call might (DOES!) retry and cause events to get added multiple times due to the side-effects in `process-event`.  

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