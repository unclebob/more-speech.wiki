# Event Context

The `event-context` is contained within the [[ui-context|architecture]].  It is a simple atom.  It's purpose is to contain event related global data.

Check out the s/defs in the `more-speech.nostr.events` module.

The `event-agent` contains:

    {
      :chronological-text-events []
      :text-event-map {}
      :nicknames {}
      :profiles {}
      :keys {}
      :read-event-ids #{}
      :tabs {}
      :selected-id 0
      :event-history []
      :back-count 0
      :backing-up false
    }

 * **:chronological-text-events** I don't use this anymore, and I should probably get rid of it; but it just seems so useful.  It was used in an older version before I switched to using Swing.  It contains a list of all the event ids in chronological (or perhaps reverse chronological) order.  
 * **:text-event-map** A map that relates an id to its event.  The event has been translated from the JSON format into Clojure format.  
 * **:keys**, **:read-event-ids**, **:nicknames**, **:profiles**, and **:tabs** simply hold the [[setup|getting_started]] files that are read in when the application starts.
 * **:selected-id** The id of the event that is currently selected.
 * **:event-history** contains a vector of all the events that have been selected in this session.  The selections are tuples of `[tab-name id]`.  
 * **:back-count** The cumulative number of times the user has used the back and forward functions.  It is the position from the end of the event-history that is currently being displayed.
 * **:backing-up** Set to true when either the `Back` or `Forward` button has been pressed.  Cleared as soon as the corresponding selection event finishes.