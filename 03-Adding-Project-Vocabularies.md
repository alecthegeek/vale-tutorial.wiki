# Adding Project Specific Vocabularies to Vale

__Note__: This content was adapted from the blog post
[Add Vale to Your Project](https://alecthegeek.gitlab.io/blog/2024/05/add-vale-to-your-project/)
by [@alecthegeek](https://www.github.com/alecthegeek).

## Get the Project Terminology Correct

The Vale style guide comes with [build in](https://vale.sh/docs/styles#vale) rules
that are specific to how words are spelt.

1. `Vale.Terms` and `Vale.Avoid`: This processes [vocabulary](https://vale.sh/docs/topics/vocab/) lists which are case sensitive

1. `Vale.Spelling`: This uses a [default](https://github.com/errata-ai/en_US-web)
    Hunspell dictionary (via the [`spelling` check](https://vale.sh/docs/checks/spelling).

Later we'll look using other Hunspell dictionaires and using the spelling check in more detail,
but for now we are going to add terms to a project vocabulary list (option 1 above).

### Vocabularies

These are stored outside the style guide directories
in `.styles/config/vocabularies/<VocabName>/`.

Each `<VocabName>` directory should contain one or two files called `accept.txt` and `reject.txt`.

There can be as many `<VocabName>` directories as needed. The `.vale.ini` files will list which ones to use, and for this
example we will have a single vocabulary called `ProjectVocab`.

```sh
mkdir -p .styles/config/vocabularies/ProjectVocab/
```

Refer to the documentation link above for more details. For now let's fix the vocabulary issues in the example text.

```sh
echo 'repos?'  >> .styles/config/vocabularies/ProjectVocab/accept.txt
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

When Vale is run "repo" and "repos" are no longer flagged as errors.
Because vocabulary words are case sensitive we know that we'll get the correct capitalisation checked as well.

Using vocabularies has a couple of advantages over other spell checking tools in Vale.

1. No need to maintain a custom Hunspell dictionary
1. The word list is stored outside the ruleset directories.
   This makes it easier to maintain a list of terms without changing any current style rules.

## Note

* Make sure you commit the `.vale.ini` file and the `.syles` directory to your source code repo
  for re-use by other writers and the CI/CD automation processes.

