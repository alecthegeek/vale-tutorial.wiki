---
title: 'Anatomy of a Vale Style Rule'
date: 2024-11-27T23:02:20Z
Tags: [CI/CD, Documentation]
Categories: [Technical]
draft: false
summary: 'How Vale Structures Rules in a Style Guide'
---

This is the third in an occasional series on adding workstation automation to your technical writing project:

[Part 1](../add-vale-to-your-project/): Add [Vale](https://vale.sh/) text linting to your project

[Part 2](../spell-check-with-vale/): Setting up Spell Checking in Vale

Part 3: Anatomy of a Vale Style Rule (this article)

Part 4: Automate documentation linting on the workstation with [Lefthook](https://evilmartians.com/chronicles/lefthook-knock-your-teams-code-back-into-shape) for Git.

<!-- Part 5: Lint your OpenAPI specification documents with [Spectral](https://docs.stoplight.io/docs/spectral/) -->

## Note:

In part 1 we:

1. Installed Vale
2. Created a basic configuration
3. Installed a couple of style guides
4. Ran a basic lint of our sample prose
5. Fixed spelling mistakes by adding to a project vocabulary file.

In part 2

1. Create a custom style guide that performs spell checking for both US and British English
2. Increase the linting level to give us more detailed feedback

In this post we'll look "under the hood" at how a Vale Style Rule work and how to create custom rules.ZZ

We'll assume you already understand the basics of Vale (see part 1 and part 2)

{{<
    image src="https://vale.sh/images/vale/mac.png"
    alt="Screenshot of Vale output in the macOS terminal"
    caption="Image Credit: The [Vale project](https://vale.sh)"
>}}

## Structure of a Style Guide

A style guide is stored inside the project directory,
under the [`StylesPath`](https://vale.sh/docs/topics/config/#stylespath)
location.

Each Style Guide consists of a single directory with set of
YAML files, each YAML file contains a single Rule.

For example if we configure `.vale.ini` with 

```ini
; Where all the Vale related files live
StylesPath = .styles

; Third party style guides for download
Packages = Readability, write-good

MinAlertLevel = suggestion
; Settings for all Files
[*]
; Which style guides apply
BasedOnStyles = Readability, write-good, Vale

```

and then run `vale sync` the following files
are installed into a our project tree

```text
.styles
├── Readability
│   ├── AutomatedReadability.yml
│   ├── ColemanLiau.yml
│   ├── FleschKincaid.yml
│   ├── FleschReadingEase.yml
│   ├── GunningFog.yml
│   ├── LIX.yml
│   ├── SMOG.yml
│   └── meta.json
└── write-good
    ├── Cliches.yml
    ├── E-Prime.yml
    ├── Illusions.yml
    ├── Passive.yml
    ├── README.md
    ├── So.yml
    ├── ThereIs.yml
    ├── TooWordy.yml
    ├── Weasel.yml
    └── meta.json
```

It's possible for style guide to include other type of files
(see the [Hugo Style](https://github.com/errata-ai/Hugo/tree/main/Hugo)
for an example) but we won't discuss those
here.

So each of YAML file is a single rule, which we can examine
in more detail.

Let's look at the Write Good E-Prime style rule, which is
explained in this Wikipedia [article](https://en.wikipedia.org/wiki/E-Prime)

```yaml
extends: existence
message: "Try to avoid using '%s'."
ignorecase: true
level: suggestion
tokens:
  - am
  - are
  - aren't be
  - been
  - being
  - he's
  - here's
  - here's
  - how's
  - i'm
  - is
  - isn't
  - it's
  - she's
  - that's
  - there's
  - they're
  - was
  - wasn't
  - we're
  - were
  - weren't
  - what's
  - where's
  - who's
  - you're
```

All rules follow a similar structure.

1. An `extends` mandatory parameter which defines the specific type of rule.
   In Vale terminology the "rule type" is referred to a
   [check](https://vale.sh/docs/styles#checks)
   (previously called an extension point, this term is still in transition).

   The checks are documented on the Vale [website](https://vale.sh/docs/styles#checks)
   but we will dig into some examples here

   The example above extends the `existance` check.

   > The most general extension point is existence. As its name implies, it looks for the “existence” of particular tokens.
   >
   > -- The Vale [Docs](https://vale.sh/docs/checks/existence).

1. All checks also have an optional set of common parameters.
   * `message`: Message displayed when rule fails
   * `level`:   The alert level, defines when the rule is ignored (default is warning)
   * `scope`:  The parts of the document to which the rule applies (default is "everything that is not markup")
   * `link`:  Link to relevant section of the style guide documentation
   * `limit`: Number of times this rule will trigger an alert in the current file

1. Finally a set of parameters which are specific to the check,
   in this case
   [`tokens`](https://vale.sh/docs/topics/styles/#existence:~:text=array-,A%20list%20of%20tokens%20to%20be%20transformed%20into%20a%20non%2Dcapturing%20group.,-exceptions) and [`ignorecase`](https://vale.sh/docs/topics/styles/#existence:~:text=bool-,Makes%20all%20matches%20case%2Dinsensitive.,-nonword).
   Many of these parameters are also optional.

None of this is very intuitive in my opinion, so the best approach is to look at existing examples, and experiment, whilst referring to the docs.

So let's experiment:

Set up a `.vale.ini` with the following contents:

```ini
StylesPath = .styles

Packages = write-good

[*]

BasedOnStyles = write-good
```

```
vale sync
vale example_markdown.md
```

We get number of messages, none of which relate the E-Prime rule, which we really interested in.

So let's switch off the rules and only use the E-Prime rule. Also remember that:

1. By default Vale only flags messages tha have the warning level or greater
1. The E-Prime rule is configured to trigger on the suggestion level.

There are few options:

1. Configure the specific rule to trigger at a different level and turn of all the other rules.

```ini
StylesPath = .styles

Packages = write-good

[*]

write-good.E-Prime = warning
```

Now when Vale is run we only get alerts relating to E-Prime and they have been elevated to
warnings.

This approach gives a fine level of control over which rules are run and how. For example
see the Canonical docs [config](https://github.com/canonical/praecepta/blob/main/vale.ini)
file on how you could chose to use this.

