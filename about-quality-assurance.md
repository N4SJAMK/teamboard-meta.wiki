# About the quality assurance
This document is about the testing process of Teamboard reference product. Document contains descriptions of used tools, testing strategies and used methods. Testing is done continuously while developing the product.

## Methods
**Stress testing**

**Model-based acceptance testing**  
Acceptance testing is executed on Teamboard's website in model-based fashion. Objectives of these tests are to verify the performance and functionality of the product before delivering it to end users.  

Model-based testing works in a way that System Under Test (SUT) has an abstract model that represents it's wanted behavior. Abstract Test Cases are then derived from the model but they cannot be directly executed against the SUT, so there needs to be executable Test Cases derived from them. These Test Cases can be executed against the SUT and do the actual testing process.  

Test Cases are generated from the states of the model. For example login, register, workspace and board views. Basically every possible path between the states is generated as a new Test Case and tested indepentendly. This results to a complex map of possible combinations and plenty of Test Cases. Some software also allow the use of weights which can be used to simulate the user behavior. For example some users could add more tickets while others would be more interested in removing and moving them.

Model-based testing is kinda like blackbox testing since the Test Cases are derived from the model instead of source code.

## Tools
**Locust**

**Ixonos Visual Test**

**fMBT**
