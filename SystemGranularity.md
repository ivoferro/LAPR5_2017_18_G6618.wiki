# System Granularity

When designing a system with several components we should start by analysing the architecture of the whole system to understand the intercommunications and dependencies. The architectural model 4+1 was used to describe our system.

---

## Scenarios

The scenarios describe the activities, typically use cases, that will occur in our system. They must always be taken in consideration when making design decisions.

![Scenarios View Image](img\system_granularity\scenarios_view.png)

---

## Logical View

The logical view identifies the components and interfaces that each component offers. We have created several components with distinct responsibilities to guarantee cohesion.

![Logical View Image](img\system_granularity\logical_view.png)

---

## Implementation View

As a complement to the logical view, the implementation view clearly shows the dependencies between the several modules that make the system.

![Implementation View Image](img\system_granularity\implementation_view.png)

---

## Deployment View

All the appllications will be deployed on the cloud. Microsoft Azure, Amazon Web Services and Google Cloud Platform were the choosen platforms.

![Deployment Deployment Diagram.jpg](https://bitbucket.org/repo/Mr5kBzr/images/131675592-Deployment%20Deployment%20Diagram.jpg)

---

## Process Views

To understand the interactions and dependencies between components, some of the main processes will be shown.

### Sell Medicines

![Sell Medicines Image](img\system_granularity\sell_medicines_process_view.png)

### Plan Deliveries

![Plan Deliveries Image](img\system_granularity\plan_deliveries_process_view.png)

---

[Back to Documentation](Documentation.md)