# Regnator

Regnator is a rule-based decision engine, To simply put it - Regnator will help to come up with the decision by using business rules defined on well-defined facts within a domain. 

The word Regnator means - Ruler or Decision Maker.

E.g - Let’s take order domain, The decision of whether to have special handling for order is based on the type of order, order value, and product category. 

In this example - order_type, order_value and product_category becomes facts, handling_type becomes result (It could be Special, Normal) and rules are the conditions which you express for special handling 

    E.g - order_type == “PHYSICAL_SALE_ORDER” & order_value > 10000 & product_category IN (‘Mobile’, ‘Laptop’)

## What Regnator offers
### Tenant and context-aware rule and fact management
Regnator allows you to define the tenant and multiple contexts within a tenant and allow you to define facts, rules, and results mapped to each tenant and a context. To ease the fact management (As facts are tied to domain/tenant), re-using of the facts across multiple contexts of a tenant is supported.
### Versioning and Change Management
Since any change to the definition of facts, results and rules could impact a decision to a larger extent, hence right versioning for easy rollback and also lose coupling all these entities to ensure the impact of changes on selected use-cases.
### RESTful APIs for Management and Execution
Regnator exposes the RESTful APIs for facts, results and rules management and also for the rule execution. All the APIs are tenant and context-aware.
### Rule execution traceability
Rule execution trace is captured to explain why the specific rule been fired and what’s the result returned to the specific call.
