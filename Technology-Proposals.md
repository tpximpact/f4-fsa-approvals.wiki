This document will outline the potential solutions for storing and tracking FBO applications, and activities relating to approved FBOs.  It will illustrate the benefits and risks of each solution, along with what decisions would need to be made to determine suitability of a solution.

Roughly speaking, any solution will fall into one of three categories:
1. Bespoke software solutions
2. No-code solutions, e.g. using K2 or PowerApps
3. Off the shelf (OTS) products

It would not be necessary to have one category for the entire technical solution, as it is possible to mix the three categories together depending on their suitability for each area.  For example, a bespoke application could be built for FBOs to submit applications, which could interact with a No-Code/OTS back end.

There are some general pros and cons for each category, regardless of area.

### Bespoke software solutions

Pros:
+ Tailored to the exact problem being solved
+ Gives a more streamlined experience
+ Better able to adapt to non-ideal requirements, e.g. legacy applications
+ Better able to handle changing requirements over time, e.g. data changes

Cons:
- Requires development of a technical strategy, e.g. cloud, framework, language, database
- Requires work to maintain solution, e.g. devops, on call developers
- Expensive to develop
- Expertise needed in specifying, managing and running software projects

Suitability:
+ Where there is a problem an existing product does not solve
+ Where there is an appetite to take on software infrastructure, which is significantly more complex than IT infrastructure
+ Where the solution should be closely tailored to the problem

### No code solutions

Pros:
+ Can be developed without significant technical expertise
+ Faster initial development
+ Visual 'Drag and drop' builder means non-technical product owners can develop solution themselves, reducing technical translation effort
+ Platform concerns are handled by the product

Cons:
- Business logic is usually the key area of complexity in a large software project, not code
- Tools and practices around software, e.g. data migrations, testing & error handling are not commonly featured
- Vendor lock in
- Visual Logic Editors are not as well suited as code for modelling complex logic, as they have to account for 2D layout

Suitability:
+ Where the problem being solved is likely to need several iterations (like code)
+ Where the problem is low complexity, involving simple processes and workflows
+ Where the problem can be solved by connecting existing products via decision trees
+ For prototyping by non-technical users
+ For low-throughput applications where performance is not a concern

### Off the shelf products

Pros:
+ Low/no technical expertise needed
+ No development time
+ Maintenance and platform concerns typically handled by the product
+ Can often be extended to perform bespoke tasks
+ Usually 'battle-tested'

Cons:
- Vendor lock in
- Can sometimes be modelled in too generic a manner, causing issues with business specific processes.  E.g. your process must fit their product, rather than the other way round.
- Can be expensive to extend, even trivially.

Suitability:
- Where the problem being solved is common
- Where there is not an appetite for developing a bespoke solution
- Where the product would integrate well into the company IT strategy
- Where the product and vendor is trusted
- Where any additional functionality needed is relatively low, and can be added to the product

***

### Combining Solutions

The solutions above can be applied in combination to where they best fit.

![Example Architecture](https://user-images.githubusercontent.com/4345596/87462824-6bde7300-c608-11ea-89cc-3bf43f3a1d07.png)

For example, case management is often very similar from business to business, involving tracking data and documents against a business or entity.  This functionality involves significant development effort, and is of little value to re-develop.  Taking Microsoft Dynamics as a suitable example of such a tool, the questions to ask are:

* Can this tool store the data we need to store?
* Which of our processes are not available out of the box?
* Can the processes be built in external systems and fed into the tool in question?

For example, in Microsoft Dynamics the following entities are available with REST APIs
* [Account](https://docs.microsoft.com/en-us/dynamics365/customer-engagement/web-api/account?view=dynamics-ce-odata-9) - An entity representing a business
* [Contact](https://docs.microsoft.com/en-us/dynamics365/customer-engagement/web-api/contact?view=dynamics-ce-odata-9) - An entity representing a person

Since both of these entities have a uniquely identifiable value, information or processes that are not possible to store in Dynamics could be handled in bespoke systems referencing those IDs.

In contrast, systems that handle data capture and storage are better modelled as bespoke systems as there is maximum control over how the data is validated, stored and presented.  For example, an FBO application could end in a bespoke web application storing the data in a related database.  It could expose the application data via a REST API to allow any interested system to retrieve it.

No-code systems could then be used to connect these systems together, for example - after saving a finalized FBO application, the bespoke web app could call out to start a workflow in a no code system.  This no-code system would then benefit from the ability to model the resulting automated process in a way that can be refined cheaply.  The final output of these combined systems could result in the creation or updating of a record in an off the shelf case management system.