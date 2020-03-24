### Specifications
All [issues](https://github.com/cynerge/conventions/issues) that fall under a developer's domain (features and bugs) are required to have peer-reviewed specifications before any code is written.
1. Create a [**list of specifications.**](https://github.com/cynerge/conventions/issues/11)
1. Ask another developer to review and approve the specs.
1. If the feature requires both frontend and backend work, create a data contract.
***


### Data Contracts
[**Data contracts**](https://github.com/cynerge/conventions/wiki/Data-Contract:-cars) capture pertinent information such as the URL, request type, and JSON response for the API endpoints. The contract enforces documentation and creation of APIs that separate the backend from full-stack code. By building a data contract upfront, we’re able to align data types to user stories, identify API design issues early in the development lifecycle, and ensure the UX design aligns with the app’s functionality.

 

***

### Coding Guidelines
Follow these guidelines while working on an issue:
1. Write code to meet the specifications of the issue - nothing more, nothing less.
1. Adhere to any design requirements (wireframes or mockups).
1. **QA your own work**: Run through using the feature from start to finish and make everything in the app is working as expected -- no new bugs are introduced and no errors in the console.
1. Perform basic **regression testing**: ensure no other areas of the application have been effected by your code changes.
1. **Review your own code**: Make sure your code is up to snuff before asking another developer to spend their time on it.

***

### PRs, QA, and Deployment
This area covers what generally occurs after a developer has finished writing their code, it has been approved, and is ready to go on to production.
1. After your code has been peer-reviewed and approved it can be merged into the proper branch.
2. Carry out any necessary deployments.
3. Non-technical QA done by non-devs will be performed on staging environments
4. If the code passes QA on staging, it can be merged into prod and the developer's work is complete.