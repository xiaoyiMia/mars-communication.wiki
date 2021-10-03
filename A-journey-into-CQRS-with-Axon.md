This is an implementation journey to practice on CQRS. The CQRS part is referencing the material provided by Microsoft [Exploring CQRS and Event Sourcing](https://github.com/xiaoyiMia/cqrs-journey). Instead of .Net technicals, I am using [Axon](https://docs.axoniq.io/reference-guide/) with Java. 

For a concert booking system, the business logic is very similar to the conference registration described in the [book](https://www.microsoft.com/en-us/download/confirmation.aspx?id=34774)

## OrderAggregate
```java
@Aggregate
@Data
public class Order {
  @AggregateIdentifier
  private String orderId; // Cannot be updated
  private State state;

  @CommandHandler
  public Order(RegisterToConferenceCommand orderCommand) {
    // Raise an event
    apply(new OrderPlacedEvent(
        orderCommand.getOrderId(),
        orderCommand.getConferenceId(),
        orderCommand.getBookedSeats().stream()
            .map(seat -> new OrderPlacedEvent.Seat(UUID.randomUUID().toString(), seat.getTypeId(), seat.getQuantity()))
            .collect(Collectors.toList())
    ));
  }

  @EventSourcingHandler
  public void on(OrderPlacedEvent event) {
    this.orderId = event.getOrderId();
    this.state = State.CREATED;
  }

  protected Order() {}

  private enum State {
    CREATED, BOOKED, REJECTED, CONFIRMED
  }
}
```
`@Aggregate` annotation is an Axon component, indicated that this class is an aggregate. We have the `@AggregateIdentifier` annotation on the `orderId` property, therefore each order will have an instance of this aggregate class. The method that handles a command must be annotated with `CommandHandler`, and the `@EventSourcingHandler` indicates that the annotated method is used when the Aggregate is 'sourced from its events'.

Here, the constructor `Order` is actually handling the `RegisterToConferenceCommand` and raising the `OrderPlacedEvent`, and we initialize the `orderId` and `state` property when we need to handle the `OrderPlacedEvent`.
> Note that the Aggregate Identifier **must** be set in the `@EventSourcingHandler` of the very first Event published by the aggregate. -- **[Axon](https://docs.axoniq.io/reference-guide/axon-framework/axon-framework-commands/modeling/aggregate)**

