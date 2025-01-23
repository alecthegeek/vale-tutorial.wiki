# Structure of a Style Guide

A style guide is normally stored inside the project directory,
under the [`StylesPath`](https://vale.sh/docs/keys/stylespath)
location.

Each Style Guide consists of a single directory with set of
YAML files, each YAML file contains a single Rule.

For example if we configure `.vale.ini` with 

```ini
; Where all the Vale related files live
StylesPath = .styles

; Third party style guides for download
Packages = Google

; Settings for all Files
[*]
; Which style guides apply
BasedOnStyles = Google, Vale

```

and then run `vale sync` the following files
are installed into a our project tree

```text
.styles
└── Google
    ├── AMPM.yml
    ├── Acronyms.yml
    ├── Colons.yml
    ├── Contractions.yml
    ├── DateFormat.yml
    ├── Ellipses.yml
    ├── EmDash.yml
    ├── Exclamation.yml
    ├── FirstPerson.yml
    ├── Gender.yml
    ├── GenderBias.yml

    ...
    ├── WordList.yml
    ├── meta.json
    └── vocab.txt
```

(Some lines have been deleted for brevity)

It's possible for style guide to include other type of files
(see the [Hugo package](https://github.com/errata-ai/Hugo/tree/main/Hugo)
for an example) but we won't discuss those
here.

Each YAML file is a single rule, which we can examine in more detail.

Let's look at the Google Acronyms rule, which is
explained [here](https://developers.google.com/style/abbreviations).

```yaml
extends: conditional
message: "Spell out '%s', if it's unfamiliar to the audience."
link: 'https://developers.google.com/style/abbreviations'
level: suggestion
ignorecase: false
# Ensures that the existence of 'first' implies the existence of 'second'.
first: '\b([A-Z]{3,5})\b'
second: '(?:\b[A-Z][a-z]+ )+\(([A-Z]{3,5})\)'
# ... with the exception of these:
exceptions:
  - API
  - ASP
  - CLI
  - CPU
  - CSS
  - CSV
  - DEBUG
  - DOM

...
  - USB
  - UTF
  - XML
  - XSS
  - YAML
  - ZIP
```

(Some lines have been deleted for brevity)

All rules follow a similar structure.

1. An `extends` mandatory parameter which defines the specific type of rule.
   In Vale terminology the "rule type" is referred to as a
   [check](https://vale.sh/docs/styles#checks)
   (previously called an extension point, this term is still in transition).

   The checks are documented on the Vale [website](https://vale.sh/docs/styles#checks).
 

   The example above extends the [`conditional`](https://vale.sh/docs/checks/conditional) check.


1. All checks also have an optional set of common parameters:

   * `message`: Message displayed when rule fails
   * `level`:   The alert leve. An alert level of error will have Vale return return a non zero exit status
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

Packages = Google

[*.md]

BasedOnStyles = Google
```

```
vale sync
vale wiki/Home.md
```

We get number of messages, none of which relate the E-Prime rule, which we really interested in.

So let's switch off the rules and only use the E-Prime rule.

```ini
StylesPath = .styles

Packages = Google

[*]

write-good.E-Prime = warning
```

Now when Vale is run we only get alerts relating to E-Prime.

This approach gives a fine level of control over which rules are run and how. For example
see the Canonical docs [config](https://github.com/canonical/praecepta/blob/main/vale.ini)
file on how you could chose to use this.

You can also add comments to your markup to switch specific rules on and off
as the file is processed.


For example:

```markdown

* Facebook Privacy Center:  https://www.facebook.com/privacy/center/

<!--
vale ProjectStyle.Spelling_AU = NO
vale ProjectStyle.Spelling_US = YES
-->

* Facebook Privacy Center:  https://www.facebook.com/privacy/center/

<!--
vale ProjectStyle.Spelling_AU = YES
vale ProjectStyle.Spelling_US = NO
-->

* Facebook Privacy Center:  https://www.facebook.com/privacy/center/

```

Note: This example is based on the examples executed in the demo [script](../blob/main/demo.sh)

## Creating your Own Style Guide Rules

Creating a complete Vale style scratch can be a frustrating process,
especially when you are trying to learn the details (some of which
are a little arcane).

To this end you should make extensive use of third party style guides
adapting them where necessary.
A [list](98-Example-Style-Guides) is provided to help you find
useful style guides, and most are freely licensed.
However some are more complete than others and you should carefully
vet the contents for suitability.


