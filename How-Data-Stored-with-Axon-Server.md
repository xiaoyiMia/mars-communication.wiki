With Axon Server, by default, data is stored in two places: A configured DB to store aggregates and sagas, and Axon Server's Event Storage to store events.

# Store Aggregates and Sagas
By using the spring boot starter, we can config H2 DB to store this information. By default, there will be 3 tables created: ASSOCIATION_VALUE_ENTRY, SAGA_ENTRY, and TOKEN_ENTRY.

## TOKEN_ENTRY Table
This table stores configuration information.
![TOKEN_ENTRY Table Data Example](https://github.com/xiaoyiMia/mars-communication/blob/develop/src/main/resources/token_entry_table.JPG)
Once an event (requires a saga) has been processed, the `token` value of the saga processor will be updated.

## ASSOCIATION_VALUE_ENTRY Table
This table stores saga instance-related information.
![ASSOCIATION_VALUE_ENTRY Table Data Example](https://github.com/xiaoyiMia/mars-communication/blob/develop/src/main/resources/association_value_entry_table.JPG)
ASSOCIATION_KEY and ASSOCIATION_VALUE is the information we provided for each Sage Event Handler
```
@SagaEventHandler(associationProperty = "reservationId")
public void handler(ReservationAcceptedEvent message)
```
The records stored in this table will be deleted after a saga's lifecycle ends.

## SAGA_ENTRY
![SAGA_ENTRY Table Data Example](https://github.com/xiaoyiMia/mars-communication/blob/develop/src/main/resources/saga_entry_table.JPG)
Same as the ASSOCIATION_VALUE_ENTRY table, the records stored in this table will be deleted after a saga's lifecycle ends.

# Axon Server's Event Storage
By default, the events information is stored under the `data/default` folder, and we could use Axon Server Console to retrieve events.
![Event Data Example](https://github.com/xiaoyiMia/mars-communication/blob/develop/src/main/resources/event_data.JPG)
The `aggregateIdentifier` is the ID of the aggregate that creates the event.

## follow up questions
* Where is command information stored? 
  * It should be related to something stored in the H2 DB (might be TOKEN_ENTRY) since commands information cannot be found after the application server shuts down.
* What's the `traceId` and the `correlationId` in an event record?
* How does the event processor know which saga instance should be used when sending an event?
* Will a Saga instance and its related objects' instances be cleaned up from memory before it reaches the end state? If not, what happens if there is a high volume and thousands of sagas need to be created per second? (Could try with concurrent testing. Using Jmeter?)
