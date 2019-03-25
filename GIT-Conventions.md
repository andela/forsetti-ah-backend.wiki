# GIT Conventions

The following conventions will help uniformity in our GIT workflow

## Branch naming 

Branches created should be named using the following format:

>{issue type}/{pivotal tracker id}-{issue summary}

*issue type* -  Indicates the context of the branch and should be one of:

* story
* bug
* task

*Pivotal Tracker Id* - The ID of the PT story associated with the branch

*issue summary* - Short 2-3 words summary about what the branch contains


**Example**

> story/111504508-resources-rest-endpoints

***

## Commit message
A commit message consists of a **header**, a **body* and a **footer**, separated by a blank line.

Note: Any line of the commit message cannot be longer than 100 characters! This allows the message to be easier to read on github as well as in various git tools.
~~~~
 <Story ID>-<type>(<scope>): <subject>
 <BLANK LINE>
 <body>
 <BLANK LINE>
 <footer>
~~~~

**Message Header**

 *Story ID* - The ID of the PT story associated with the commit

 *type* - This describes the kind of change that this commit is providing

 * story (story)
 * fix (bug fix)
 * docs (documentation)
 * style (formatting, missing semi colons, …)
 * refactor 
 * test (when adding missing tests)
 * task (maintain)

*story* - Scope can be anything specifying place of the commit change. For example events, kafka, userModel, authorization, authentication, loginPage, etc...

*subject* - This is a very short description of the change.

* use imperative, present tense: “change” not “changed” nor “changes”
* don't capitalize first letter
* no dot (.) at the end

**Message Body**

* just as in **subject** use imperative, present tense: “change” not “changed” nor “changes”
* includes motivation for the change and contrasts with previous behavior

**Message Footer**

Finished, fixed or delivered issue types should be listed on a separate line in the footer prefixed with "Finishes", "Fixes" , or "Delivers" keyword like this:

~~~~
[(Finishes|Fixes|Delivers) Story ID]
~~~~
A reminder would be to think of completion this way:

* We **Finish** tasks, so for a `task` issue type, the footer should read:

  ~~~~
  Finishes Story_ID
  ~~~~

* We **Fix** bugs, so the footer for a `bug` issue type would be:
  ~~~~
  Fixes Story_ID
  ~~~~

* We **Deliver** stories, so the footer for a `story` issue type would be:
  
  ~~~~
  Delivers Story_ID
  ~~~~
