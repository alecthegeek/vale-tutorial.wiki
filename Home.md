# Upgrade your Docs-As-Code Foo with the Vale Text Linter

## Welcome to the vale-tutorial wiki!

This content was originally developed by 
[Alec Clews](https://github/alecthegeek) for the 
[Everything Open](https://2025.everythingopen.au/) conference
Jan 2025. Some material has been adapted from Alec's original blog posts.

This wiki provides the axample content to demonstrate Vale.
It also contains the workshop notes.

Note: Many mistakes and bad writing has examples have been left in
as examples for Vale to report.

<!-- #TODO Add notes about project repo and how to run the demo -->

You can find the project repo on [GitLab](https://github.com/alecthegeek/vale-tutorial).


## Introduction

### Why are we doing this?

“Writers” need consistency and and improved productivity 
Style Guide Automation (a.k.a Text Linting or Testing Docs) can help
Both on the Desktop and in CI/CD pipeline

Examples:
* Verification against Project Style Guides
* Spell Checking and project Vocabularies
* Grammar Checking and the Rules of Language
* Readability Metrics

## What is Vale?

Vale is a command line tool that provides a number of features

* Lints text to provide suggestions for improvements and finds spelling errors
* Provides a range of style guides to use or adapt
* A number of freely available third party style guides can also be used
* Custom dictionaries and project vocabularies
* Create your own style guides
* Extensible via custom style guides and scripts
* Command Line Use – add to your Git hook scripts and CI/CD pipeline
* Also works in your editor via Language Server Protocol
* Standalone – no LLM connection required

# What Vale is Not!

Vale can lint your text against a style guide, and provide spellchecking.
However other tools are needed in the "Docs As Docs" toolkit.
For example: Lychee, Prettier and Plantuml.

