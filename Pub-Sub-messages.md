Pub/Sub messages

# Patterns
If an entity has a sub-state `(9substate)`, the following subscriptions can be available:

* `(entity)/(substate)/get`
* `(entity)/(substate)/set`   (if appropriate)
* `(substate)/get`     (useful to enumerate different entities that all support a given `(substate)`
If `(substate)` changes, the entity publishes:
* `(entity)/(substate)`     with all information that concerns this substate.


# Entity subscriptions
* `(entity)/info/get`     publishing to this enumerates all substates of an entity, publishing `(entity)/info`
* `info/get`              publishing to this enumerates all entities and causes all of them to publish `(entity)/info`



