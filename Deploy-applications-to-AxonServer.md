I choose to use AxonServer to run my applications for now, since it's easy to start and could satisfy all my requirements so far. We may consider switching to other alternatives since Axon SE doesn't cluster. 

If you don't matter pay for it, there is a charged version of Axon which is more powerful.

## Start Axon Server
First, we need to download the AxonServer package. There is also a docker image provided by Axon.
Unzip the package and under the root of the server folder, run the command `java -jar axonserver.jar`.
And the Axon Server console could be visited via `http://localhost:8024`

## Run Applications
Go to the project folder and run the spring boot application `mvn clean package spring-boot:run -pl order-service -am`

## Query Event and Command
By default, Axon will save all the events and commands into a configured DB. Right now, since we are just running this application locally, we could just use h2. Visit `http://localhost:{application-port}/h2-console` and connect with the info spring provided, you will see there are some tables created automatically.
