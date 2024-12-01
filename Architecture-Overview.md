### Components and Workflow:
1. **ApiGateway**:
   - Acts as the entry point for all client requests.
   - Routes these requests to appropriate microservices.

2. **Microservices**:
   - **Product Service**:
     - Manages product-related data.
     - Stores information in a **MongoDB** database (optimized for flexible schema and scalability).
   - **Production Order Service**:
     - Handles the production or manufacturing process orders.
     - Uses a **PostgreSQL** database for structured data management.
   - **Order Service**:
     - Manages customer orders.
     - Uses **MongoDB** for flexible order storage.
   - **Payment Service**:
     - Processes and tracks payments.
     - Uses **PostgreSQL** for reliable payment data storage.
     - Integrates with **Mercado Pago** for external payment handling.
   - **Client Service**:
     - Manages customer information and profiles.
     - Relies on a **PostgreSQL** database.

3. **Message Broker** (RabbitMQ):
   - Ensures reliable and asynchronous communication between services.
   - Used to publish and subscribe to events such as order creation, payment status updates, or production notifications.

4. **External Payment Gateway** (Mercado Pago):
   - Handles external payment processing for transactions initiated by the **Payment Service**.

### Communication:
- The **ApiGateway** forwards client requests to the appropriate microservice based on functionality.
- Services communicate with their dedicated databases and the **Message Broker** for event-driven workflows.
- The **Payment Service** connects to **Mercado Pago** for secure external payment processing.

### Database Choices:
- **PostgreSQL**: Used for structured, relational data like payments, production orders, and clients.
- **MongoDB**: Utilized for unstructured or semi-structured data such as products and orders, offering flexibility and scalability.

This architecture is modular, leveraging microservices for scalability, a message broker for decoupling, and specialized databases for optimized data handling. It ensures that the system can handle high loads and complex business workflows efficiently.

![image](https://github.com/user-attachments/assets/6503df1c-5194-44b3-8a9d-bc8d0d708cae)

