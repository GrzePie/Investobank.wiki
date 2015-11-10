Test cases specified in the assignments can be found in `Citi.Investobank.IntegrationTests`

Role of the audit trail is fulfilled by `IInvestobankTradingModel` implementation - which stores all requests and results in event-sourcing-kind-of way. It could for example be saved to an object store.

There should be added regular log as well, for debugging. 

Another thing which should be added is fault handling. 

Unit test coverage isn't perfect - but I hope it shows my skills regarding testing.

Solution might seem a bit too bloated, but I wanted it to present at least some of my skills.

#### Issue with test cases
Solution is created to fulfill the test cases specified. Seems like the calculations assumed, that `Broker` pays commission to customer, when customer is selling `Digicoins` (commission is added to quoted amount, instead of being subtracted). 