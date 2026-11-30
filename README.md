T Level Digital Software Development
Student Reference & Writing Framework
A practical reference guide for T Level Digital Software Development (DSD) students completing:

Task 1B – Design
Task 1C – Generative AI
Task 2A – Develop
Task 2B – Test and Document
This framework provides a consistent process for planning, designing, developing, testing, documenting, and submitting evidence throughout the Software Development Occupational Specialism.

Important: The live Pearson Set Task Brief, mark scheme, official templates, and assessment rules always take priority over this framework.

Purpose
This guide helps students:

Understand what evidence to produce
Communicate technical decisions clearly
Follow a structured development process
Produce traceable evidence from requirements to testing
Apply consistent documentation standards
Prepare for live assessment conditions
Core Principle: Traceability
High-quality software development evidence should demonstrate a clear connection between:

Requirement
    ↓
Design
    ↓
Development
    ↓
Testing
    ↓
Change & Retest
    ↓
Submission
Every important requirement should be traceable through the complete development lifecycle.

Development Workflow
Practice Cycle
FRAMEWORK
    ↓
I DO
    ↓
WE DO
    ↓
YOU DO
    ↓
CHECK
    ↓
FEEDBACK & IMPROVE
    ↓
GITHUB COMMIT
Live Assessment Cycle
READ
    ↓
PLAN
    ↓
PRODUCE
    ↓
TEST & RECORD
    ↓
CHECK
    ↓
EXPORT & OPEN
    ↓
SUBMIT & LOCK
Task 1B – Design
Goal
Create design evidence that allows:

A client to understand the proposed solution
Another developer to build the solution without guessing
Required Core Evidence
1. Design Overview
Should communicate:

Users
Requirements
Scope
Main journeys
Key technical problems
2. Visual / Interface Designs
Should show:

Inputs
Outputs
Navigation
Guidance
Accessibility considerations
Success and error states
3. Data Requirements
Should define:

Data items
Data types
Validation
Ownership
User feedback
4. Design Review
Evaluate:

Coverage
Consistency
Feasibility
Risks
Improvements
5. Architecture & Separation of Concerns
Show:

Presentation layer
Application/business layer
Data layer
Information flow
Responsibilities
Recommended Supporting Methods
Choose three methods that best communicate the solution:

User Journey / Navigation Map
Data Dictionary
ERD (Entity Relationship Diagram)
Structured Pseudocode
Flowchart / Process Design
Task 1C – Generative AI
Goal
Use AI responsibly to investigate focused programming problems.

The objective is not to generate complete solutions.

Students should:

Define a focused problem
Create a structured prompt
Review the output critically
Test the result
Refine where necessary
Make an evidence-based decision
AI Investigation Process
THINK
    ↓
PREDICT
    ↓
PROMPT
    ↓
EXPLAIN
    ↓
TEST
    ↓
REFINE
    ↓
RETEST
    ↓
COMPARE
    ↓
USE / ADAPT / REJECT
The 4U Check
Before using AI-generated code, confirm:

Understand
Can you explain the code?

Useful
Does it solve the actual requirement?

Use Correctly
Is it in the correct layer and architecture?

Verify
Have you tested it independently?

Task 2A – Develop
Goal
Build a maintainable and working prototype from the approved design.

Focus on four quality areas:

1. Functionality
Verify that:

Features work as intended
Processing is meaningful
Data operations behave correctly
Users receive appropriate outcomes
2. Code Organisation & Maintainability
Ensure:

Clear separation of responsibilities
Meaningful naming
Reusable code
Appropriate comments
Maintainable structure
3. User Experience
Support:

Clear labels
Instructions
Feedback
Accessibility
Error recovery
Recommended Error Pattern
WHAT went wrong
        ↓
HOW to correct it
        ↓
WHAT to do next
4. Security & Safeguards
Implement and test:

Server-side validation
Ownership checks
Session controls
Authentication
Authorisation
Prepared statements
Data protection measures
Recommended Architecture
Presentation Layer
Technology: HTML / CSS

Responsible for:

Forms
Pages
Navigation
User-facing output
Should NOT contain:

Raw SQL
Database logic
Business Logic Layer
Technology: PHP

Responsible for:

Validation
Rules
Decisions
Sessions
Authentication
Authorisation
Data Layer
Technology: SQL / MySQL

Responsible for:

Data storage
Retrieval
Updates
Relationships
Should NOT contain:

UI logic
Presentation concerns
Expected Information Flow
Presentation Input
        ↓
PHP Validation & Business Rules
        ↓
Controlled SQL / MySQL Operation
        ↓
PHP Processes Result
        ↓
Presentation Response
Task 2B – Test and Document
Goal
Provide evidence that requirements work correctly and that changes are justified.

Testing should demonstrate:

Success paths
Failure paths
Security controls
Boundary conditions
Accessibility considerations
Recommended Test Types
Type	Purpose
Normal	Verify expected behaviour
Boundary	Verify limits
Invalid	Verify error handling
Security	Verify protection mechanisms
Integration	Verify end-to-end behaviour
Regression	Verify changes haven't broken existing functionality
Accessibility	Verify user access requirements
Failure → Change → Retest
Maintain evidence of the full improvement cycle:

FAILURE
    ↓
CAUSE
    ↓
CHANGE
    ↓
RETEST
    ↓
RESULT
    ↓
REGRESSION TEST
Do not remove failed tests. Demonstrating improvement is valuable evidence.

GitHub Best Practices
Use GitHub as a reference library, not an answer bank.

Recommended repository contents:

Design evidence
AI investigations
Source code
Test evidence
Change logs
Version records
Development notes
Commit Examples
feat: add booking validation
fix: ownership check bug
test: add security test cases
refactor: separate data access layer
docs: update task evidence
Eight Reusable Development Patterns
Form → Validation → Corrective Error
Form → INSERT → Confirmation
ID → SELECT → Display
Authenticated User → SELECT Own Data
Ownership Check → UPDATE
Login → Password Verification → Session
Session/Role → Access Decision
Related Records → JOIN → Meaningful Output
Final Questions
Before submission, ask yourself:

Task 1B
Could a client understand it, and could a developer build it without guessing?

Task 1C
Can I explain, test, and judge the AI output?

Task 2A
Does the feature work, and could another developer maintain it?

Task 2B
What exact evidence proves it?

Key Concepts
Term	Meaning
Authentication	Verifying who a user is
Authorisation	Verifying what a user can do
CRUD	Create, Read, Update, Delete
FR	Functional Requirement
NFR	Non-Functional Requirement
Prepared Statement	Safe SQL operation using parameterisation
Ownership Check	Verifying a record belongs to the current user
Regression Test	Rechecking existing functionality after a change
Separation of Concerns	Separating presentation, business logic, and data access responsibilities
Traceability	Linking requirements through design, code, tests, and changes
Vertical Slice	Complete feature from input through output
Licence
Educational reference material for T Level Digital Software Development students. Refer to Pearson assessment guidance and your institution's policies for official requirements.
