# GIT Conventions

The following conventions will help uniformity in our GIT workflow

## Branch naming 

Branches created should be named using the following format:

>{story type}-{2-3 word summary}-{pivotal tracker id}

*story-type* - Indicates the context of the branch and should be one of:

* ft == Feature
* bg == Bug
* ch == Chore

*story-summary* - Short 2-3 words summary about what the branch contains

**Example**

> ft-resources-rest-endpoints-111504508

***

## Commit message

Commits should be made with the format:

>[story-type #[pivotal-tracker-id]] Description of task that has been implemented.

>story-type - Indicates the context of the branch. Should be one of:

* Feature
* Bug
* Chore
* Example

> [Feature #111504652] Add status code assertion in tests

***

## Pull request
The PR title should be named using the following format:

> #[STORY_ID] Story description

**Example**

> #111504508 Build out REST Endpoints for Resources (CRUD)

## PR Description Template (Markdown)
The description of the PR should contain the following headings and corresponding content in Markdown format.

#### What does this PR do?
#### Description of Task to be completed?
#### How should this be manually tested?
#### Any background context you want to provide?
#### What are the relevant pivotal tracker stories?
#### Screenshots (if appropriate)
#### Questions:


**Example**

![](https://raw.githubusercontent.com/andela/bestpractices/master/img/git-naming.png)

***

This Wiki is abstracted from 
[Andela Git naming conventions and best practices](https://github.com/andela/bestpractices/wiki/Git-naming-conventions-and-best-practices).