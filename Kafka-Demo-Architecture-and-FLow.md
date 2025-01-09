## Kafka Architecture:

![image](https://github.com/user-attachments/assets/f82420c0-5d6a-48bc-a45a-8661aada7ff1)

## Data Flow:
![image](https://github.com/user-attachments/assets/0f462a8a-d853-4e02-9390-ec6e12e9ac06)

## Metrics Flow:
![image](https://github.com/user-attachments/assets/dde58b57-35e2-4e39-9ee3-5d6fc5dd5d00)

## Network Structure:
![image](https://github.com/user-attachments/assets/34862ad5-ce2f-45c5-b756-2075abf8690f)

## Container Network Architecture
![image](https://github.com/user-attachments/assets/2e15679b-5971-4cfc-9e22-98197fda3360)

## Container Details
### ZooKeeper
* Manages Kafka cluster state
* Handles broker coordination

### Kafka
* Message broker
* Handles pub/sub messaging

### SEQ
* Collects logs
* Provides monitoring dashboard

### Application
* Produces messages
* Consumes messages
* Sends metrics to SEQ

