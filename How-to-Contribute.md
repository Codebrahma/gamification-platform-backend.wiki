# Contributing to Code

## What can be a contribution ?

1. Logging bugs
2. Submitting pull requests
3. Reporting issues
4. Creating suggestions.

## How to know what can you contribute ?
Check out the [issues list](https://github.com/Codebrahma/gamification-platform-backend/issues?utf8=%E2%9C%93&q=is%3Aopen+is%3Aissue).

## Contribution work flow.
1. Fork the repo. (Direct clone won't work. If you didn't read this it shows that you are a lazy person. Why ? Because we spend so much of time creating ReadMe and then you will try with direct clone which won't work. Now that it doesn't work you will blame us for not giving Write access. Eventually you will end up reading this since we will point this out)
2. Clone your fork.
3. Make a branch for your feature or bug fix
4. `yarn` to install dependencies
5. Write the code with complete test coverage
6. Add yourself to the [contributor's list](https://github.com/Codebrahma/gamification-platform-backend/blob/dev/CONTRIBUTORS.md) by doing `yarn contributors:add`
7. Commit your changes
 - [Commitizen](https://github.com/commitizen/cz-cli) works with this repo. You can install the CLI globally (`yarn global add commitizen`) where you can then create formatted commit messages with `git cz` by filling out a few required fields
8. Push your branch to your fork
9. Create a pull request from your branch on your fork to `dev` on this repo
10. Get your work merged in!

**Note:** For more information on how to install NPM modules globally on UNIX systems without resorting to `sudo`, refer to [this guide](http://www.johnpapa.net/how-to-use-npm-global-without-sudo-on-osx/).

## How to sync your Fork with the latest ?
1. Clone your fork:
```.bash
git clone git@github.com:YOUR-USERNAME/YOUR-FORKED-REPO.git
```
2. Add remote from original repository in your forked repository:
```.bash
# navigate into project directory
cd into/cloned/fork-repo

# Add 'upstream' repo to list of remotes
git remote add upstream https://github.com/Codebrahma/gamification-platform-backend.git

# Verify the new remote named 'upstream'
git remote -v
```
Whenever you want to update your fork with the latest upstream changes, you'll need to first fetch the upstream repo's branches and latest commits to bring them into your repository:

```.bash
# Fetch from upstream remote
git fetch upstream

# View all branches, including those from upstream
git branch -va
```

3. Updating your fork from original repo to keep up with their changes:
```.bash
git pull upstream master
```

### Prerequisites to contribution

- [Git](https://git-scm.com)
- [Node.JS](https://nodejs.org/en/), `>= 8.9.1, < 9.0.0`
- [Yarn](https://yarnpkg.com/en/), follow the [installation guide](https://yarnpkg.com/en/docs/install)

## Build and Run

If you want to understand how the platform works or want to debug an issue, you'll want to get the source, build it, and run the tool locally.

### Getting the sources

```
git clone https://github.com/Codebrahma/gamification-platform-backend.git
```

### Build

```bash
script to run the project
```

### Run

To test the changes you launch a development version of gamification-platform-backend, which you are currently editing.

**OS X and Linux**

```bash
osx run script
```

**Windows**

```bat
windows run script
```

### Automated Testing


### Linting


## Work Branches
Even if you have push rights on the Codebrahma/gamification-platform-backend repository, you should create a personal fork and create feature branches there when you need them. This keeps the main repository clean and your personal workflow cruft out of sight.

## Pull Requests
To enable us to quickly review and accept your pull requests, always create one pull request per issue and [link the issue in the pull request](https://github.com/blog/957-introducing-issue-mentions). Never merge multiple requests in one unless they have the same root cause. Be sure to follow our [[Coding Guidelines|Coding-Guidelines]] and keep code changes as small as possible. Avoid pure formatting changes to code that has not been modified otherwise. Pull requests should contain tests whenever possible.


To improve the chances to get a pull request merged you should select an issue that is labelled with the [`help-wanted`](https://github.com/Codebrahma/gamification-platform-backend/issues?q=is%3Aopen+is%3Aissue+label%3A%22help+wanted%22) or [`bug`](https://github.com/Codebrahma/gamification-platform-backend/issues?q=is%3Aopen+is%3Aissue+label%3A%22bug%22) labels. If the issue you want to work on is not labelled with `help-wanted` or `bug`, you can start a conversation with the issue owner asking whether an external contribution will be considered.

## Suggestions
We're also interested in your feedback for the future of Gamification Platform. You can submit a suggestion or feature request through the issue tracker. To make this process more effective, we're asking that these include more information to help define them more clearly.


## Discussion Etiquette

In order to keep the conversation clear and transparent, please limit discussion to English and keep things on topic with the issue. Be considerate to others and try to be courteous and professional at all times.w