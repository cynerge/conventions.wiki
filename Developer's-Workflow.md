### Specifications
All [issues](https://github.com/cynerge/conventions/issues) that fall under a developer's domain (features and bugs) are required to have peer-reviewed specifications before any code is written.
1. Create a list of specifications. [Here is an example.](https://github.com/cynerge/conventions/issues/11)
1. Ask another developer to review and approve the specs.
1. Get wireframes / mockups if they exist.
1. If you are a frontend developer working on a feature that requires backend work, create a data contract like [this example.](https://github.com/cynerge/conventions/wiki/Data-Contract---Cars)

***

### Development
All developers must follow these guidelines while working on an issue:
1. Write code to meet the specifications of the issue - nothing more, nothing less.
1. Adhere to any design requirements (wireframes or mockups).
1. **QA your own work**: Run through the entire feature several times and make sure it's working perfectly.
1. **Review your own code**: Make sure your code is up to snuff before asking another developer to spend their time on it.

***

### PRs, QA, and Deployment
This area covers what generally occurs after a developer has finished writing their code, it has been approved, and is ready to go on to production.
1. After your code has been peer-reviewed and approved it can be merged into the proper branch.
2. Carry out any necessary deployments.
3. Non-technical QA done by non-devs will be performed on staging environments
4. If the code passes QA on staging, it can be merged into prod and the developer's work is complete.