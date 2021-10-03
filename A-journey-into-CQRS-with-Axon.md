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

## RegisterToConferenceCommand
```java
@Data
public class RegisterToConferenceCommand {
  @TargetAggregateIdentifier
  private final String orderId;
  private final long conferenceId;
  private final List<Seat> bookedSeats;

  @Data
  @AllArgsConstructor
  public static class Seat {
    private final long typeId;
    private final int quantity;
  }
}
```
`@TargetAggregateIdentifier` indicates which aggregate instance should handle this command.

## OrderPlacedEvent
```java
@Getter
@AllArgsConstructor
public class OrderPlacedEvent {
  private String orderId;
  private long conferenceId;
  private List<Seat> seats;

  @Getter
  @AllArgsConstructor
  public static class Seat {
    private String orderItemId;
    private long typeId;
    private int quantity;
  }
}
```

## RegistrationProcessManager
The registration Process Manager is a Sage that controls multiple subtransactions within a single higher-level translation.
```java
@Saga
public class RegistrationProcessManager {

  private String orderId;
  private ProcessState state = ProcessState.NOT_START;

  @Autowired
  private transient CommandGateway commandGateway;

  @StartSaga
  @SagaEventHandler(associationProperty = "orderId")
  public void handler(OrderPlacedEvent message) {
    if(this.state == ProcessState.NOT_START) {
      this.orderId = message.getOrderId();
      this.state = ProcessState.AWAITING_RESERVATION_CONFIRMATION;

      String reservationId = UUID.randomUUID().toString();
      SagaLifecycle.associateWith("reservationId", reservationId);

      commandGateway.send(new MakeSeatReservationCommand(
          message.getConferenceId(),
          reservationId,
          message.getSeats().stream().mapToInt(OrderPlacedEvent.Seat::getQuantity).sum())
      );
    } else {
      throw new InvalidOperationException();
    }
  }


  enum ProcessState {
    NOT_START, AWAITING_RESERVATION_CONFIRMATION, AWAITING_PAYMENT, COMPLETED
  }
}
```
> A single Saga instance is responsible for managing a single transaction. That means you need to be able to indicate the start and end of a saga's life cycle. 
By default, a new saga is only started if no suitable existing saga (of the same type) can be found. You can also force the creation of a new saga instance by setting the forceNew property on the @StartSaga annotation to true.

`@StartSaga` annotation indicates this method is a start point of this Saga, and `associationProperty = "orderId"` makes this Saga initiate instance based on the `orderId`. This means that one order will have on Sage instance.
`CommandGateway` provides methods helping us to push commands into the CommandBus managed by Axon.

### Thinking
Why do we need this `Registration Process Manager`?
We could let the Order aggregate handling the events like `ReservationAccepted` or `PaymjentSucceed` directly. But again, in that way, Order aggregate is coupled with seat reservation and payment. Considering the booking process could be extremely complex, it's better to have a third component to handle all the logic that involves other aggregates.

### What't next
After we implemented the very basic logic of push and handle commands and events, we could try to [run our application on a server](https://github.com/xiaoyiMia/mars-communication/wiki/Deploy-applications-to-AxonServer).

looking at the project now, it's definitely not a micro-services, all the business logic is coupled. Let's decouple them and [split them into different services](https://github.com/xiaoyiMia/mars-communication/wiki/The-architecture-of-micro-services).