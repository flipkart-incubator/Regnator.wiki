# Decision/Inference Engine Domain Knowledge 
## Facts
Facts are nothing but a set of business attributes with concrete values. For e.g. In order domain, order_type, order_amount are the facts.
## Fact Content
### Primitive, Custom Data Types 
Each fact can have values of any data types, some of the facts will have values of simple data type like String, Integer, Float etc and some facts could have custom data types which is represented through JSON Schema. 
### Content Validations
Based on the data types defined for facts, many validations could be defined for both syntactic and semantic validations. Various validations like Inclusion, range, primitive data type validations are provided.

## Facts Types
### Static Facts
Static facts are true facts directly available from domain sources. E.g - order_type, order_amount etc.
### Dynamic Facts
Facts which are derived from one or many static facts are called dynamic facts. 
    
    E.g - If order_type is SALE and order_amount > 10000 then order_transact_type is LARGE_SALE etc.

## Rule Expression
Rule is simple expression consisting of fact, operator and value in the form of <:fact :operator :value> 
  
   E.g - <vertical equals mobile>
## Rule Operators
Rule operator expresses logical operation needs to be executed between fact and value, possible kind of operators are mentioned below.
### Equality
Checks for equality of the value of the fact with a literal value. Various extensions of the equality operators are also supported like Equals, NotEquals, NotBlank etc. 
### Inclusion
Checks for the inclusion of values of facts in a predefined set of values. Various versions of inclusion operators are supported like ContainsAll, SubsetOf, NotSubSetOf, ContainsAny etc
### Comparison
These operators compare the values of facts with defined values as part of expression like GreaterThan/Equals, LessThan/Equals etc.
### Rule Join
Since business rules are always complex in nature, which means it’s been combination multiple simple rules joined through different join operators provided.
### Conjunction
Two or many rules could be joined using conjunction operator to achieve AND operator function, simply expressed using “ALL” operator for a list of rules.

    E.g - If there are multiple simple rules expressed and rule condition operator is ALL which means, ALL the simple rules have to meet the condition.
### Disjunction
Two or multiple rules could be joined using disjunction operator to achieve OR operator function, Operator used is “ANY”  for a list of rules.

    E.g - If there are multiple simple rules and you want to express complex rule to achieve even one of the rule evaluated to be true then use this operator.
### Negation
To negate the intent of the simple rule, then use this rule join operator to achieve. An operator used is “NONE”  for the list of rules.
## Rule Types
There are 2 types of rules which Regnator offers
### Inference Rule
The rule which is evaluated as part of the rule and arrives at a value for the dynamic facts which will be eventually used for further chained rule evaluation.
### Decisive Rule
The rule which arrives at decision-based on final facts (dynamic and static), Usually this is composed of multiple inference rules.


## Result
The result is a final decision which Regnator arrives at after evaluating multiple rules, For a given decision context and a tenant, There will be set fo results defined and given a set of facts values there will be only one result [Decision]

   E.g - For a grading use-case, the grade is the result name and result set values are A, B, C, D
## Tenant
Regnator is a multi-tenant rule-based decision engine, Every management and rule execution action should be scoped to a tenant. 

Facts defined within a tenant could be shared across multiple decision contexts, usually, a tenant is tied to the Domain and facts within a domain are usually common in nature.

E.g - VRP, SANTA
## Decision Context

Decision context is another aspect to further scope the rule, result management and execution, decision context could be mapped to the use-case within a tenant.

 E.g - Within VRP tenant - Customer Grading, RC selection are decision contexts
