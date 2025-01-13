# Adding Project Specific Vocabularies to Vale

__Note__: This content was adapted from the blog post
[Add Vale to Your Project](https://alecthegeek.gitlab.io/blog/2024/05/add-vale-to-your-project/)
by [@alecthegeek](https://www.github.com/alecthegeek).

## Get the Project Terminology Correct

The Vale style guide comes with [build in](https://vale.sh/docs/topics/styles/#built-in-style) rules that are specific to how words are spelt.

1. `Vale.Terms` and `Vale.Avoid`: This processes [vocabulary](https://vale.sh/docs/topics/vocab/) lists which are case sensitive

1. `Vale.Spelling`: This supports Hunspell dictionaries, ignore lists (which are both case insensitive), and filters.
   We won't discuss ignore lists or filters any further.
   Please consult the Vale [docs](https://vale.sh/docs/topics/styles/#ignoring-non-dictionary-words) for more information on these topics

1. Additionally the substitution extension point can be used to hightlight spelling mistakes.

Later we'll look installing Hunspell dictionaires and using a subsitution rule in more detail,
but for now we are going to add terms to a project vocabulary list (option 1 above).

### Vocabularies

These are stored outside the style guide directories[^1]
in `.styles/config/vocabularies/<VocabName>/`.

[^1]: `.styles/Readability` and `.styles/write-good` in our example above

Each `<VocabName>` directory should contain one or two files called `accept.txt` and `reject.txt`.

There can be as many `<VocabName>` directories as needed. The `.vale.ini` files will list which ones to use, and for this
example we will have a single vocabulary called `ProjectVocab`.

```sh
mkdir -p .styles/config/vocabularies/ProjectVocab/
```

Refer to the documentation link above for more details. For now let's fix the vocabulary issues in the example text.

```sh
printf 'repos?
Hanselman\n' >> .styles/config/vocabularies/ProjectVocab/accept.txt
```

Then modify the `.vale.ini` file and add a `Vocab` entry:

```text
StylesPath = .styles

Packages = write-good, Readability

MinAlertLevel = error

Vocab = ProjectVocab

[*.md]

BasedOnStyles = Vale, Readability, write-good
```

When Vale is run "Hanselman", "repo" and "repos" are no longer flagged as errors.
Because vocabulary words are case sensitive we know that we'll get the correct capitalisation checked as well.

Using vocabularies has a couple of advantages over other spell checking tools in Vale.

1. No need to maintain a custom Hunspell dictionary and
1. The word list is stored outside the ruleset directories.
   This makes it easier to maintain a list of terms without changing any current style rules.

## Next Steps

* Make sure you commit the `.vale.ini` file and the `.syles` directory to your source code repo
  for re-use by other writers and the CI/CD automation processes.

* Consider adding additional style guides:

  * Vale already has a selection of [pre-packaged](https://github.com/errata-ai/packages) rulesets available for download (a package).
    (We already installed the `write-good` and  `Readability`)

  * Other organisations have also [published](98-Example-Style-Guides) their Vale style guides.

