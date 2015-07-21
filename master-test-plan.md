##  INTRODUCTION
This is the master test plan for a product called Contriboard.

### Project and project objective


### Objective of the master test plan

The objective of the Master Test Plan is to inform all of the individuals involved in testing about the testing process approach, including the mutual relations and activities.
This plan describes approach and activities.

### Involved in creating the master test plan

This test plan is created by Mikko Kemppinen and Arttu Moto

### Client

Clients are normal people who are using Contriboard.

### Provider

JAMK University of Applied Sciences provides Challenge Factory with workspace, skills, computers and techonolgy.

### Scope

New upcoming testable features can be found in [Roadmap](https://github.com/N4SJAMK/teamboard-meta/wiki/product-roadmap). Application's testable functionalites are determined via use cases. Each use case is tested with correct and incorrect inputs for high coverage. 

### Out of scope


### Preconditions and assumptions

### Acceptants and acceptance criteria
Acceptance of tested functionality is based on the correct way of working for that specific functionality. Any function cannot overthrow the application. Serious errors can't exist in the compulsory functionalities of the application. Manual test cases are predetermined for passing or failing. 

##  DOCUMENTATION

### Basis for the master test plan

### Standards

##  TEST STRATEGY
Interface is tested via Robot Framework, FMBT and manual testcases. 
Stability will be tested with looped automation test running Robot Framework scenario tests. 
All the stability test stats are saved for later inspecting and analyzing. 
Reliability and functionality is tested in addition.

### Product risk analyses

##  APPROACH

Each test [scenarios](https://github.com/N4SJAMK/teamboard-test/tree/master/robot-framework/ContriboardTestScenarios/ScenarioTests) are created by following imaginary stories about clients using the application. For effective automation testing the stories follow an common storyline for a normal user. 



## Test levels
### 1. Unit testing 
  * The programmer creates functional tests during the coding phase. Created test can be found [here](https://github.com/N4SJAMK/teamboard-client-react/tree/master/test)(functional testing).

### 2. System testing

Functional testing
 
  * Automated Robot Framework scenarios are performed in SUT(System under test) to find any new failures before integration(regressio). 
  * Manual test case pool is also created, executed and can be found [here](http://st2015.n4sjamk.org/Testlink1911/index.php?caller=login).
  * Explorative testing is done during the development phase.
  * Regressio testing methods are [fMBT](https://github.com/N4SJAMK/teamboard-test/tree/master/fmbt). "linkki mallipohjaiseen kuvaan"

Non-functional testing

  * Stability will be tested with looped automation test running Robot Framework [scenario](https://github.com/N4SJAMK/teamboard-test/tree/master/robot-framework/ContriboardTestScenarios/ScenarioTests) tests. All the stability test stats are saved for later inspecting and analyzing. Reliability and functionality is tested in addition. 
  * For performance testing Locust is used as a tool for performance testing. Application is stressed with enough users and then tested how much the system can handle.

### 3. Acceptance testing
  * Automated Robot Framework [scenarios](https://github.com/N4SJAMK/teamboard-test/tree/master/robot-framework/ContriboardTestScenarios/ScenarioTests) are again performed in SUT(System under test) to find any new failures before acceptance(regressio). This is also the smoke test phase.

### Goal
Our main goal is a successful test management and documentation over the project development phase.

### Short description

### Responsible

<< Optional: test environment to be used >> 

### Phasing per test level 

### Test products



### Review plan

Entrance and exit criteria for each test level

Optional: Functional Acceptance Test

Optional: User Acceptance Test 1.Go/No go 12 1.ORGANIZATION 14 1.Organization structure 14 1.Roles, tasks and 

responsibilities 14 1.<< Optional: Trainings- and coaching’s necessity >> 14 1.Structure of meetings 14 1.Structure of 

reporting 15 1.Completion 15 1.INFRASTRUCTURE 

### Test environments 

### Test tools
Robot framework with selenium2 library is used for automation tests.

Testlink is used as an documentation tool for all the tests, including manual tests. Manual tests are executed and reported in Testlink for later inspection. This gives us the control to observe and manage result statistics during the testing phase.

Same scenarios are used for stability tests...

FMBT...

### Office setup

##  MANAGEMENT

### Test process


### Test infrastructure management

### Test product management

### Defects procedure

### TEST PROCESS RISKS AND COUNTERMEASURES

## GLOBAL ESTIMATION & PLANNING

### Estimation

### Planning

### Milestones

GLOSSARY 2This is the master test plan for a product called Contriboard.