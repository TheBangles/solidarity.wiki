### Context
Blockchain is fundamentally a peer to peer (P2P) network that eliminates the middle man. However, the tradeoff of P2P is scalability -- each transaction between peers may need to be customized, which results in a very slow process. In designing Solidarity, we have to balance P2P and scalability.

### Example
A potential feature is charity validation: funds from donors will only be dispersed to a charity if it has achieved its target metrics (e.g. reduce recidivism by 10%). Implementing this feature will ensure that money will only reach organizations that can do the job.

An implementation purely focused on scalability would require a middle man to manually check if the charity achieved its metric. A pure P2P version would have customized code that performs the validation.

### Decision
The team behind Solidarity has decided to go forward with the version focused on scalability. Our priority is to increase the adoption of charity platforms using blockchain. We are deprioritizing P2P because we would require additional engineers to create customized code for each contract.
