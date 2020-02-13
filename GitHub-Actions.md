## GitHub Actions

### Relevant GitHub Actions documents

- [GitHub Actions Documentation Hub](https://help.github.com/en/actions)
    - [Getting started with GitHub Actions](https://help.github.com/en/actions/getting-started-with-github-actions)
    - [Configuring and managing workflows](https://help.github.com/en/actions/configuring-and-managing-workflows)
    - [Language and framework guides](https://help.github.com/en/actions/language-and-framework-guides)
    - [Building actions](https://help.github.com/en/actions/building-actions)
- [Software installed on GitHub-hosted runners](https://help.github.com/en/actions/reference/software-installed-on-github-hosted-runners)
- [Using environment variables](https://help.github.com/en/actions/configuring-and-managing-workflows/using-environment-variables)
- [Events that trigger workflows](https://help.github.com/en/actions/reference/events-that-trigger-workflows)

### Current Oryx GitHub Actions

- [`azure/appservice-build`](https://github.com/Azure/appservice-build)
    - Builds an Azure Web App on Linux using the Oryx build system

### Creating a new GitHub Action

- Follow the steps outlined [here](https://microsoft.sharepoint.com/:w:/r/teams/ReleaseManagement/RM/_layouts/15/Doc.aspx?sourcedoc=%7B29DBB667-CC7B-4784-A884-A21C7E761F89%7D&file=Process%20to%20create%20a%20new%20GH%20Action.docx&wdLOR=c0A7BA75C-D516-4104-95CF-EB08570B7EE5&action=default&mobileredirect=true&cid=60f530df-dc02-4b3a-add7-8e883e177894)
    - Create a new _private_ repository through the Open Source portal
    - Verify that the Oryx team has administrator permissions in the new repository
    - Add any missing legal files to the repository
    - Update the `README.md` to clearly define the action's purpose and provide example end-to-end flows
    - Once the repository has received legal approval from the Open Source team, and the GitHub Action vTeam has approved the repository, move the repository from private to public
    - Publish a release to the GitHub Marketplace (following the steps below for release a new version)

### Releasing a new version of a GitHub Action

- Determine the new version of the action based on the changes being made
    - Refer to the [`action-versioning.md`](https://github.com/actions/toolkit/blob/master/docs/action-versioning.md) file for more information on versioning a release.
- Create a new branch called `vX`, `vX.Y` or `vX.Y.Z`, depending on the type of version update (major, minor, patch)
- Verify that this new branch has all of the latest changes from the development branch
- Create a new GitHub release with a title and tag that is the same as the branch name
    - Enable the checkbox for **Publish this Action to the GitHub 
    - For the **Primary Category** drop-down menu, choose "Deployment"
    - Ensure that the description of the release includes a list of changes made for the release, as well as the contents of the `README.md` for reference 