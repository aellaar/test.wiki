# Naming Conventions for Flows and Steps
**Use descriptive names that indicate the content or purpose for any name.  **
## Project Folder Structure 
### Root Folder: 
All lower-case
Example: ****my-project****
### Subfolders: 
Use all lowercase names for subfolders. 
Separate multiple words with hyphens or underscores . 
Examples: **src (source code) docs**
**(documentation) tests (test cases) data (data files) config**
**(configuration files) assets (static assets like images, stylesheets,**
**etc.)** 
### Nested Subfolders: 
Maintain consistency with naming conventions in nested subfolders. 
Examples: **src/components (components within the**
**source code folder) docs/user-manual (user manual within the**
**documentation folder)** 

### Special Folders: 
Use specific folder names for special purposes. 
Examples: **dist (distribution or output folder) temp**
**(temporary files or cache folder) scripts (utility scripts or automation**
**tools)** 
### Versioning: If version control is used, include version
numbers in folder names for different project versions.Examples:
my-project-v1.0 my-project-v2.0 ##Abbreviations: Use common and widely
understood abbreviations to keep folder names concise. Avoid excessive
abbreviation to maintain clarity and readability.

Flows: Use verbs or verb phrases to describe the action or purpose of
the flow. Use Pascal casing, starting with a capitalized letter.
Examples: IngestClaimsFlow, HarmonizeClaimsFlow.

Entities: Use singular nouns to represent entities. Use Pascal casing,
starting with a capitalized letter. Examples: Claim, Customer, Policy.

Flow Modules: Use Pascal casing for flow module names, starting with a
capitalized letter. Append the word \"flow\" at the end of the module
name for clarity. Examples: IngestClaims.flow.json,
HarmonizeClaims.flow.json, FinalizeClaims.flow.json

Step Definitions: Use camelCase for step definition names. Use
descriptive and meaningful names that indicate the purpose or action of
the step definition. Examples: ingestStepDefinition,
mappingStepDefinition

Step Options: Use camelCase for step option names. Use descriptive and
meaningful names that indicate the purpose or content of the option.
Examples: batchSize, threadCount, targetEntity Entity Modules: Use
Pascal casing for entity module names, starting with a capitalized
letter. Append the word \"entity\" at the end of the module name for
clarity. Examples: Claim.entity.json, Customer.entity.json.

Entity Templates: Use Pascal casing for entity template names, starting
with a capitalized letter. Append the word \"template\" at the end of
the template name for clarity. Examples: Claim.template.xml,
Customer.template.xml.

Entity Collections: Use lowercase names for entity collections. Separate
multiple words with hyphens or underscores for better readability.
Examples: claims, customers, policies.

Entity Instances: Use lowercase names for entity instances. Separate
multiple words with hyphens or underscores for better readability. Use a
unique identifier if necessary to differentiate instances. Examples:
claim-001.xml, customer-002.xml, policy-003.xml.

Gradle Build Files: Use the standard Gradle build file names: Main build
file: build.gradle (for the root project) Settings file: settings.gradle
(for configuring project settings)

Gradle Modules: Use a descriptive name for each Gradle module in your
project. Separate multiple words with hyphens or underscores for better
readability. Example: data-processing

Gradle Tasks: Use camelCase for Gradle task names. Use verb phrases to
describe the action or purpose of the task. Examples: ingestData,
runTransformation

Source Code: Use standard Java package naming conventions for source
code files. Use lowercase letters for package names. Separate multiple
words with periods for better organization. Example:
com.example.myproject

MarkLogic Modules: Use camelCase for module names. Examples:
ingestModule, transformationModule

MarkLogic Databases: Use lowercase letters for database names. Separate
multiple words with hyphens or underscores for better readability.
Examples: data-processing, user-management

Configuration Files: Use descriptive names for configuration files.
Examples: marklogic.properties, log4j2.xml

TDE files File Names: Use camelCase. Include the .tde file extension to
clearly indicate the file type. Examples: customerData.tde,
salesOrders.tde

Versioning: If multiple versions of a TDE file exist, consider including
a version number in the file name to differentiate them. Use a standard
versioning scheme, such as v1, v2, or 1.0, 2.0. Examples:
customerData_v1.tde, salesOrders_v2.tde

##Code Variables and functions should be in camelCase and start with a
letter. Global variables and constants should be in UPPERCASE. Always
end a simple statement with a semicolon. General Rules for Complex
(Compound) Statements Put the opening bracket at the end of the first
line. Use one space before the opening bracket. Put the closing bracket
on a new line, without leading spaces. Do not end a complex statement
with a semicolon

Modules: Use descriptive names for JavaScript modules based on their
functionality. Use camelCase for module names. Examples:
ingestModule.js, transformationModule.js Functions: Use camelCase for
function names. Use verb phrases to describe the action or purpose of
the function. Examples: ingestData, transformDocument Variables: Use
camelCase for variable names. Use meaningful and descriptive names that
indicate the purpose or content of the variable. Examples: documentData,
transformedResult Constants: Use UPPERCASE letters for constant names.
Separate multiple words with underscores for better readability.
Examples: MAX_ATTEMPTS, API_KEY Callback Functions: Use camelCase for
callback function names. Use verb phrases to describe the action or
purpose of the callback function. Examples: handleError, processData
Promises: Use camelCase for promise variable names. Use verb phrases to
describe the action or purpose of the promise. Examples:
fetchDataPromise, transformDataPromise Event Handlers: Use camelCase for
event handler function names. Use verb phrases to describe the action or
purpose of the event handler. Examples: handleClick, handleSubmit
Classes: Use PascalCase for class names. Use singular nouns to represent
class names. Examples: Document, User, Transform Error Handling: Use
Error suffix for error-related classes or objects. Examples:
CustomError, APIError
