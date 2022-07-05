# Architecture

`more-speech` is a hybrid application.  It is written in a _functional_ style using _Clojure_.  However, it makes heavy use of _Swing_ using the _SeeSaw_ adapter.  Swing is _not_ functional.  Not even close.  So one of the challenges within `more-speech` is to keep the functional and non-functional sides isolated from each other, while allowing them to communicate well with each other.

The primary strategy is to use a single global variable named: `ui-context`.  This variable is an `atom`, and is therefore thread-safe.  That's important because `more-speech` and `swing` run in different threads.  

`ui-context` looks like this:

    (def ui-context (atom {:frame nil
                           :event-context nil
                           :node-map {}
                           :orphaned-references {}
                           :selected-tab nil}))

 * **:frame** is the top level swing window, the `JFrame` (if you will) that holds all the other GUI components.
 * **:event-context** needs [[it's own page|event_context]].  It is an atom that contains the `keys`, `tabs`, `profiles`, and other data needed to process events.
 * **:node-map** The keys are event ids.  The value for each key is a list of all the `DefaultMutableTreeNode` objects that represent that event.  See the comment in the source code about that.  Events appear in multiple places within the tree.  I'm not convinced that's a great idea, but...
 * **:orphaned-references** It turns out that when you read events from multiple relays they can come in out of order.  Orphaned references are child events (events that are a reply to some parent) that have come in before the parent.  Think of them as forward references if you like.  We remember them here so that when the parent comes in we can build the tree properly.
 * **:selected-tab** Probably self-explanatory.  This is the name of the currently selected tab.  It is a clojure keyword.  e.g. `:all`.  

See [[Event Context|event_context]].