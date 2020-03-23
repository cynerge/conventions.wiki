### Specifications
All [issues](https://github.com/cynerge/conventions/issues) that fall under a developer's domain (features and bugs) are required to have peer-reviewed specifications before any code is written.
1. Create a **list of specifications**. [Here is an example.](https://github.com/cynerge/conventions/issues/11)
1. Ask another developer to review and approve the specs.

***


### Data Contracts
Data Contracts are necessary documents for any feature that requires both front and back end development.

How can a frontend developer know if the table they built looks correct if there is no data coming from the backend yet? Will there be empty rows, or no rows?

To avoid this common bottleneck, the frontend and backend developers can settle on how the data will look ahead of time by negotiating a data contract like in [this example for a table of cars.](https://github.com/cynerge/conventions/wiki/Data-Contract:-cars)

The frontend devs should know what data they need in order to make the UI work, and the backend devs should know how to give them that data in a way that's easy to consume. The goal here is to work together to come up with the cleanest and most minimal response object possible.

***

### Coding Guidelines
Follow these guidelines while working on an issue:
1. Write code to meet the specifications of the issue - nothing more, nothing less.
1. Adhere to any design requirements (wireframes or mockups).
1. **QA your own work**: Run through using the feature from start to finish and to make everything in the app is working as expected -- no new bugs are introduced and no errors in the console.
1. Perform basic **regression testing**: ensure no other areas of the application have been effected by your code changes.
1. **Review your own code**: Make sure your code is up to snuff before asking another developer to spend their time on it.

***

### PRs, QA, and Deployment
This area covers what generally occurs after a developer has finished writing their code, it has been approved, and is ready to go on to production.
1. After your code has been peer-reviewed and approved it can be merged into the proper branch.
2. Carry out any necessary deployments.
3. Non-technical QA done by non-devs will be performed on staging environments
4. If the code passes QA on staging, it can be merged into prod and the developer's work is complete.