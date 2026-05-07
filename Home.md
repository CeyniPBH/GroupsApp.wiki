Welcome to the GroupsApp wiki!

# GroupsApp
Design, implement, and deploy on AWS an instant messaging application called GroupsApp, similar to WhatsApp or Telegram, with a distributed architecture that is highly scalable and fault-tolerant.

## Arquitectura
The system is composed of:

|- Frontend (React)|
|-------|
|- API Gateway|
|- Auth Service|
|- User Service|
|- Group Service|
|- Message Service|
|- File Service|

|Comunicación|Infraestructura|
|-------|-----|
| - REST API, gRPC, RabbithMQ | - Docker, Kubernetes, AWS |
