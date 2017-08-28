# Code Quality

## Contents 
* [Code Review Process](#process)
* [Code Review Checklist](#checklist)
* [Github Conventions](#github)
* [Angular Coding Standards](#angular)

## Code Review

Code reviews turn programming into [deliberate practice](https://en.wikipedia.org/wiki/Practice_(learning_method)#Deliberate_practice).

They provide immediate feedback on style, clarity, robustness and other non-functional qualities of the code delivered.

Code reviews are the responsibility of everyone writing and commiting code and all code must be reviewed as part of the definition of done.

This is a peer activity - no one person should act as the bottle-neck for review completion - and everyone will be expected to contribute ideas for improvement of the code base.

Judiciously apply the [Boy Scout Rule](http://programmer.97things.oreilly.com/wiki/index.php/The_Boy_Scout_Rule).

### Process

Code reviews are completed using the GitHub pull request mechanism, with the Pull Request acting as the gateway for reviews - **code must not be merged** until a code review has been completed and any comments have been adequately addressed.

Collaborative code review is now part of the standard GitHub feature set.

See the following video for a summary: [GitHub Code Review](https://www.youtube.com/watch?v=HW0RPaJqm4g&feature=youtu.be)

### Checklist

A checklist is an effective way to make sure the contents of a pull request and code review are consistent. Omissions are difficult defects to pick up - it's hard to review something which isn't there.

An effective checklist sounds simple, but requires a lot of work.

It is expected that the checklist for code reviews should evolve over time to add or remove items which are deemed to make a difference to the quality of the outcome.

This checklist is for the benefit of the primary reviewer - aka YOU - the person submitting the pull request. Have you considered the following:

+ Unit tests written and passing
+ Coding standards adhered to
+ Coding conventions adhered to (well factored and maintainable)
+ Error Handling
+ Security considered
+ Performance considered
+ Appropriate use of logging
+ README updated?
+ Updates required for deployment?

## Coding Standards

### Database

For database we will be guided by the following conventions:

* Object names are easily understood
* Table names are not pluralized ("User" table not "Users")
* Abbreviations are few, but allowed (i.e. Qty, Amt, etc.)
* PascalCase used exclusively with the exception of certain column names (i.e. rowguid)
* No underscores
* Certain keywords are allowed (i.e. Name)
* Stored procedures are prefaced with "usp"
* Functions are prefaced with "ufn"

### Angular

#### Style Guide

All Angular code must conform to the Standard Angular [style guide](https://angular.io/guide/styleguide).

#### Naming

* Routes should be named after the page they represent (e.g. the route handling Detailed Course Information should be named detailed-course-information.js)
* Domain objects should be named after the data they represent (e.g. CourseDetails)
* Data/Query objects should be named after the operation they perform (e.g. the data object used on the add course page to insert a course should be called insert-course)

## GitHub

### Branching model

We will use the ["GitFlow"](http://nvie.com/posts/a-successful-git-branching-model/) branching model in this project

master - This branch will contain code that will be deployed to the Production environment. ALL pull requests to master, will be reviewed by the TA on the project, and it will be the decision of the TA if it gets merged into the master branch.

develop - This branch will be the local development branch which will be periodically updated through pull requests in a peer-reviewed manner. 

Each feature should be maintained in its own branch and the develop branch should be merged into this periodically.

### Use Atomic Commits

As a general rule we should strive to keep commits atomic.

That means any given commit should encapsulate a single irreducible feature, fix or improvement.

For example, don't mix bug fixes with features. Try to keep the scope of the commit to a single purpose. This will help greatly with code reviews, rollback of changes and maintaining sanity in the repository log.

### Effective Commit Messages

Good commit messages are an effective way to communicate context about a change to other members of the development team.

Let's adopt the following conventions:

1. The first line is the subject
2. All other lines contain the body
3. Separate subject from body with a blank line
4. Try to keep the subject to 60 characters max (GitHub truncates subjects longers than 69 chars with ellipsis)
5. The subject should be a proper sentence, so capitalise it
6. Do not end the subject line with a period
7. Use the body to explain _what_ and _why_ versus _how_
8. Wrap the body text at 72 characters

Full background post to these guidelines here: [Git Commits](http://chris.beams.io/posts/git-commit/)

### Branch Naming Conventions

Features: feature/mapbs-{story id}/short-description

E.g. feature/mapbs-004/list-all-courses

Bugs: bug/short-description

E.g. bug/fix-typo-course-list