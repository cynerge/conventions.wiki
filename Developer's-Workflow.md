### Specs
All [issues](https://github.com/cynerge/conventions/issues) that fall under a developer's domain (features
1. Create a list of specifications. [Here is an example.](https://github.com/cynerge/conventions/issues/11)
1. Ask another developer to review and approve the specs.
1. Get wireframes / mockups if they exist.
1. If you are a frontend developer working on a feature that requires backend work, create a data contract like [this example.](https://github.com/cynerge/conventions/wiki/Data-Contract---Cars)

### After you write the code

1. Verify every specification was met and check off their respective checkbox.
1. QA your own work. You should be confident you aren't creating any regression issues or introducing any new bugs before asking someone else to take a look at it.
1. If there was a wireframe or mockup make sure everything looks good and meets any design specs.
2. Ask for a code review.

### Once your code is approved
1. After your code has been peer-reviewed and approved it can be merged into the proper branch.
2. Carry out any necessary deployments.
3. Non-technical QA done by non-devs will be performed on staging environments
4. If the code passes QA on staging, it can be merged into prod and the developer's work is complete.