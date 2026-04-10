## Quickstart Lab
### Experience
Overall, this was a very easy tutorial to follow, and I didn't run into any issues when trying it out. There are a lot of details to parse through in the workflow run page, which for more complicated jobs I can see where this gets confusing, but it's cool to see how GitHub Actions is able to provide a ton of helpful information if a workflow run were to fail.
### YAML Configuration File
1. **Name:** Name of workflow
2. **run-name:** Name of the run listed under actions/workflows tab
3. **on:** The event to trigger the workflow; in this example, this workflow runs on a push to the repo.
4. **jobs:** Includes the list of steps to run on the specified `runs-on` runner. The run log details the output of these steps with the specified `name` as the dropdown header.
## Maven with GitHub Actions Lab
### Verify Maven Build
<img width="479" height="437" alt="Screenshot 2026-04-09 at 4 10 36 PM" src="https://github.com/user-attachments/assets/f4ab3849-2489-461f-aa87-ff4da634df97" />

### Verify Scheduled Runs
I'm not sure why the workflow didn't actually run every 5 minutes, but it did take a few tries for it to work in the first place. 

<img width="352" height="417" alt="Screenshot 2026-04-09 at 4 16 49 PM" src="https://github.com/user-attachments/assets/9e8ddc89-c474-4b47-b4e6-040402216f73" />
<img width="1233" height="324" alt="Screenshot 2026-04-10 at 12 25 06 PM" src="https://github.com/user-attachments/assets/273c984c-5428-4396-8d8c-331f6d242817" />


## Choice Board
I initially started with trying to configure GitHub's Agentic Workflow from their tutorial, but it tried using the template repo as the target rather than my forked repo, so I didn't want to mess with that.

Instead, I worked on adding the status badges to the README file, which was extremely easy to do. I will definitely start doing this for future repos.

<img width="469" height="107" alt="Screenshot 2026-04-10 at 1 06 20 PM" src="https://github.com/user-attachments/assets/d7a552ab-9904-4664-9442-1745f75dd8fa" />

