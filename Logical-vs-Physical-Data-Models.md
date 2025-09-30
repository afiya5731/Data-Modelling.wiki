# LOGICAL DATA MODELS VS PHYSICAL DATA MODELS



<img width="900" height="550" alt="image" src="https://github.com/user-attachments/assets/aacc34a0-7f2b-44a6-a31d-3a772d9431a4" />

## Representation of a logical data model
With a logical data model, business analysts and data architects can visualize operational or transactional processes in an entity relationship diagram. Logical data models define how data objects operate and transact in ways that business stakeholders understand. As such, they’re designed independently from the actual database that they’re deployed on later. 

The following diagram shows an example of a logical data model for a sports ticketing system.

<img width="1000" height="500" alt="image" src="https://github.com/user-attachments/assets/1d9e5ed2-b185-4354-b088-cda3ddaba511" />


Each table describes the data entities and their respective attributes in familiar business terms. For example, the entity person contains full_nameand last_name asattributes. For all entities, you designate a primary key (PK) to differentiate the attributes in each row. Some entities contain foreign keys (FK) to indicate their relationship to another entity in one-to-many relationships. 

## Representation of a physical data model
Physical data models provide in-depth details that help database administrators and developers implement the business logic on a physical database. These models offer additional attributes not specified in a logical data model, such as triggers, stored procedures, and data types. Because they map the data elements to an actual database, physical data models must adhere to platform-specific restrictions, such as naming conventions and usage of reserved words.  



<img width="1000" height="500" alt="image" src="https://github.com/user-attachments/assets/7cb1ba5e-b040-4115-bf6f-3d98ddaf3a36" />


In the physical data model, you state the data types for all stored data objects. You also revise the entity and attribute names to use platform-supported formats.


