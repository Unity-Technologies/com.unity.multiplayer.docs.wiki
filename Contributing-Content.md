Learn more about editing and submitting content through the GitHub website or through a cloned repo.

## Edit a page from website

On each webpage, you can select a link to edit the page:

1. On a page you find an error, click the **Edit this page** link found at the bottom. The markdown file opens in GitHub.
2. Make your edits to the file.
3. Scroll to the bottom and select **Create a new branch...** Enter a name for the branch and click **Propose Change**.

  ![](https://github.com/Unity-Technologies/com.unity.multiplayer.docs/blob/master/static/img/wiki-editlink.png)

4. Submit a PR for the branch. We will review, provide feedback, and merge when complete.

  ![](https://github.com/Unity-Technologies/com.unity.multiplayer.docs/blob/master/static/img/wiki-commit.png)

## Submit an issue

If you find an issue on a page, or want to request more information, submit an issue. You can enter issues [through GitHub](https://github.com/Unity-Technologies/com.unity.multiplayer.docs/issues/new/choose) or directly as feedback per page using the **Log an issue** link found at the bottom.

![](https://github.com/Unity-Technologies/com.unity.multiplayer.docs/blob/master/static/img/wiki-issue.png)

## Add page using GitHub

If you do not want to clone a repo and work locally, you can add a page or edit directly through GitHub. To add a page:

1. Open the [docs folder](https://github.com/Unity-Technologies/com.unity.multiplayer.docs/tree/master/docs) link. You can select another folder to best add the content, or leave it in /docs. The Unity doc team can help put it in the correct place in your pull request (PR).
1. Click Add File and select Create New File.
1. Add a filename.md at the top.
1. Copy, paste, and fill out the following in the first lines of your Markdown file:

  ```
  ---
  id: installation
  title: Installation
  ---
  ```

5. Enter your content! See [Working with Markdown](https://github.com/Unity-Technologies/com.unity.multiplayer.docs/wiki/Working-with-Markdown) for options and info.
6. Enter a commit message and a name for your branch at the bottom of the GitHub page (Create a new branch for this commit and start a pull request. option).
7. Create a PR request for your new branch. The Unity doc team will review, get your file in the navigation, and much more!

## Clone the repo

![](https://github.com/Unity-Technologies/com.unity.multiplayer.docs/blob/master/static/img/wiki-prereqs.jpg)

1. Fork and clone the repo using Git, GitHub Desktop, or other method.
1. Create a branch for your work.
1. Commit updates to your branch and submit a Pull Request (PR). 
1. Unity developers, writers, and community members will review and provide feedback.

### Docs Branching Strategy

We have three important branches with Jenkins jobs that build to dedicated servers depending on the work and process.

| Branch | Usage | Unity Docs |
| -- | -- | -- |
| `master` | Always cut branches from Master, the source of truth. You must submit a Pull Request (PR) to have work considered for merging to the site. | Unity Docs manages all PR merges. Please *do not* merge approved PRs. We will handle it! |
| `staging` | This prerelease branch will have content in a PR and ready for review/merge to the repo. We heavily test this branch strictly for prerelease for production. In-progress, development content should not be merged to this branch. | Unity Docs manages merges and maintaining the branch. Do not merge to this branch without a PR or completed reviews. |
| `sandbox` | Development branch for testing and previewing content and doc site features that are in-progress and experimental. | Unity Docs keeps this updated from master and can push branches to it for previews. |

## Write content

Edit existing markdown files or create new files for content: 

* Markdown (.md) content files are in /docs
* Images (.png, .gif, .jpg) are in /static/img
* Static downloadable files such as scripts can be saved in /static

>Important: Make sure all file names are lowercase without spaces. This includes markdown, images, and downloaded files.

See [Working with Markdown](https://github.com/Unity-Technologies/com.unity.multiplayer.docs/wiki/Working-with-Markdown) to learn more about creating files, using Markdown formats, adding images, adding navigation, and more. 

![](https://github.com/Unity-Technologies/com.unity.multiplayer.docs/blob/master/static/img/wiki-contribute.jpg)

## Submit PR

Submit a PR for the branch. PRs use a template allowing you to select the type of change, enter the purpose and changes for the PR, and a link or number for an issue/ticket. This helps Unity review and prioritize reviews. 

When complete, all PRs are reviewed, managed, and merged by Unity Technical Writers. We will expand to include maintainers as we grow.

### Labels for PRs and issues 

[Full list of labels.](https://github.com/Unity-Technologies/com.unity.multiplayer.docs/labels)

| Label | Description |
| -- | -- |
| `enhancement` | Site additions, plugins, development that aids in site generation, templates, and more |
| `new content` | New topic markdown files for content, requires navigation additions |
| `update` | Updates to existing content and files, typically does not require navigation updates |
| `documentation` | New content, updates, any issues that affect documentation |
| `type:feedback` | Feedback typically entered from the website "Log an issue" link from pages  |
| `type:feature` | Site additions, plugins, development that aids in site generation, templates, and more |
| `type:bug` | Issues with content, the site, links, typos, etc |
| `duplicate` | Closed issue due to duplicate issues/tickets, make sure to link to the original |
| `question` | Some issues are simply questions on how things work or more information, if a question add this label |
| `help wanted`, `good first issue` | Great issues for Community to claim and work on |

Status labels:

| Label | Description |
| -- | -- |
| `stat:awaiting response` | Waiting for response from the author of a PR |
| `stat:awaiting triage` | Needs triaging from the docs team |
| `stat:backlog` | Work moved to the backlog for future work |
| `stat:committed` | Work has been triaged, considered, and accepted for work |
| `stat:in consideration` | Internal Unity review and consideration of the work |
| `stats:invalid`, `stat:wontfix` | Close the issue as unneeded, not verified, etc |

Priority labels:

We will assign priority labels to best indicate highest to lowest importance for work. This will be initially determined with triage and updated as needed.