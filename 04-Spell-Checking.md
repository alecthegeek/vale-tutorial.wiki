# Spelling dictionaries

__Note__: This content was adapted from the blog post
[Spellcheck with Vale](https://alecthegeek.gitlab.io/blog/2024/05/add-vale-to-your-project/)
by [@alecthegeek](https://www.github.com/alecthegeek).

In the previous [section](03-Adding-Project-Vocabularies) we used a vocabulary list to provide a certain level of custom spell checking
for our project.
However, this does not scale and we need to exploit Vale's support for
Hunspell spelling dictionaries.

The built in Vale style guide comes with a default rule, called  "Vale.Spelling",
and a corresponding dictionary for (mostly) American English.
But the default
dictionary also contains a significant number of words that are
not US English (for example "flavour", or "programme"). Even if the projects requires 
US spelling then a US specific spelling rule will be needed

Fortunately it's easy to add dictionaries that meet your specific requirements.

This section shows how to install additional dictionaries, and create a corresponding
style guide rule to use the preferred dictionaries.

![Image of Nicholas Cage Screaming \"Yes Of Course Spelling Counts\". The text is badly formatted"]\
(src="https://media.makeameme.org/created/yes-ofcourse-spelling.jpg")

Image Credit: [Make a Meme](https://makeameme.org/meme/yes-ofcourse-spelling)

For the purposes of this demonstration we will remove the word "repo" from the vocabulary list we created previously

```sh
printf 'Hanselman\n' > .styles/config/vocabularies/ProjectVocab/accept.txt
```

1. Install your spelling dictionary

    Download a [Hunspell](https://hunspell.github.io/)
    compatible dictionary for the required language and add it to the project.
    For this example we will use Australian English

    **Note**: A Hunspell dictionary has two files, an `.aff` file and a `.dic` file.

    You may need to hunt around for the best dictionary for your project.

    Places to try include the [LibreOffice](https://github.com/LibreOffice/dictionaries)
    and [SCOWL](http://wordlist.aspell.net/dicts/) projects. I have chosen the en_US
    dictionary files from the LibreOffice project.

    Save the `aff` and `dic` in a `"STYLEPATH"/config/dictionaries`[^1] directory. For example

    [^]: The default location can [overridden](https://vale.sh/docs/checks/spelling#:~:text=You%20can%20also%20use%20the%20DICPATH%20environment%20variable%20or%20the%20dicpath%20key)

    ```sh
    (LANG=en_AU ; curl --output ".styles/config/dictionaries/$LANG.#1" --create-dirs \
      "https://raw.githubusercontent.com/LibreOffice/dictionaries/master/en/$LANG.{dic,aff}")
    ```

    This will download two new files

    ```text
    .styles/config/dictionaries
    ├── en_AU.aff
    └── en_AU.dic
    ```

    **Tip**: The `aff` and `dic` files are text, so if you are not getting the results you expect,
    browsing the dictionary files might be useful.

    **Note**: More than one Hunspell dictionary may be installed in the same directory.

2. Create a new style guide with a rule to activate the en_US dictionary

    ```sh
    mkdir .styles/ProjectStyle
    cat > .styles/ProjectStyle/Spelling-AU.yml <<EOF
    extends: spelling
    level: error
    message: "'%s' is not Australian English"
    dicpath: .styles/config/dictionaries
    dictionaries:
      - en_AU
    EOF
    ```

    **Note**: A style guide is a directory with one or more YAML files.
    In this example the style guide is called "ProjectStyle"

3. Enable the new style guide in `.vale.ini` by adding the directory name.

   ```ini
   [*.md]
   BasedOnStyles = Vale, Readability, write-good, ProjectStyle
   ```

   **Note**: Because the new style guide is already present in our `.styles` directory
   it should **not** be added to the `Packages` list. Later on you might make your
   style guide available to other projects by turning it into a Vale package.

4. Disable the default spell check provided by Vale in the project `.vale.ini` file,
   under the correct section (in this case markdown files).

   ```ini
   [*.md]
   BasedOnStyles = Vale, Readability, write-good, ProjectStyle
   Vale.Spelling = NO
   ```

   **Warning**: The white space is important.


Now when we run Vale on our example file we get

```text
<!-- #TODO Add example output -->
```

## Notes On US English

The default dictionary provided by Vale, as well as US English, contains
a large number of GB English spellings which can be confusing when
writing in US English.

Additionally, even when writing in none US English, US English spell checking
is still required in some places. For example 

> Refer to the Meta Privacy Center at https://www.facebook.com/privacy/center/

US spell checking is needed on this single line.



```sh
    (LANG=en_US ; curl --output ".styles/config/dictionaries/$LANG.#1" --create-dirs \
      "https://raw.githubusercontent.com/LibreOffice/dictionaries/master/en/$LANG.{dic,aff}")
```

```sh
cat > .styles/ProjectStyle/Spelling-US.yml <<EOF
extends: spelling
level: error
message: "'%s' is not US English"
dicpath: .styles/config/dictionaries
dictionaries:
  - en_US
EOF
```

Update our `.vale.ini` file to disable the `en_US` dictionary

```ini
; Settings for markdown files
[*.md]

; Which style guides apply to markdown
BasedOnStyles = Vale, Readability, write-good, ProjectStyle

Vale.Spelling = NO
ProjectStyle.Spelling-US = NO
```

Now Vale displays a different set of error messages.

```text
<!-- #TODO Add example Vale error
```


## Fine Grained Spelling Control

Most technical writing, even when using non US English (e.g. GB, CA, or AU),
must still on use US spelling in some places. Here is an example

* Facebook Privacy Center:  https://www.facebook.com/privacy/center/

In these places we can use [comments](https://vale.sh/docs/formats/markdown#comments)
to control style rules 

For example:

<!--
ProjectStyle.Spelling_AU = NO
ProjectStyle.Spelling_US = YES
-->

* Facebook Privacy Center:  https://www.facebook.com/privacy/center/

<!--
ProjectStyle.Spelling_AU = YES
ProjectStyle.Spelling_US = NO
-->

## Bonus Spelling Trick

The Vale engine supports an extension point called
[`substitution`](https://vale.sh/docs/topics/styles/#substitution),
which can be used to provide the writer with alternative suggestions for
common words. The GitLab docs team use this to suggest US spelling alternatives for
people who might type in British English.

I took their approach and, by applying a small sed script, adapted
to make British suggestions for US words instead.

You can find my version on [GitLab](https://gitlab.com/-/snippets/3641041),
with links to the GitLab original.

