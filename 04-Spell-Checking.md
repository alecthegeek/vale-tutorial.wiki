# Spelling dictionaries

__Note__: This content was adapted from the blog post
[Spellcheck with Vale](https://alecthegeek.gitlab.io/blog/2024/05/add-vale-to-your-project/)
by [@alecthegeek](https://www.github.com/alecthegeek).

In the previous [section]() we used a vocabulary list to provide a certain level of custom spell checking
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

![Image of Nicholas Cage Screaming \"Yes Of Course Spelling Counts\". The text is badly formatted"]
(src="https://media.makeameme.org/created/yes-ofcourse-spelling.jpg")

Image Credit: [Make a Meme](https://makeameme.org/meme/yes-ofcourse-spelling)

For the purposes of this demonstration we will remove the word "repo" from the vocabulary list we created previously

```sh
printf 'Hanselman\n' > .styles/config/vocabularies/ProjectVocab/accept.txt
```

1. Install your spelling dictionary

    Download a [Hunspell](https://hunspell.github.io/)
    compatible dictionary for the required language and add it to the project.

    **Note**: A Hunspell dictionary has two files, an `.aff` file and a `.dic` file.

    You may need to hunt around for the best dictionary for your project.

    Places to try include the [LibreOffice](https://github.com/LibreOffice/dictionaries)
    and [SCOWL](http://wordlist.aspell.net/dicts/) projects. I have chosen the en_US
    dictionary files from the LibreOffice project.

    Save the `aff` and `dic` in a specific place. For example

    ```sh
    curl --output '.styles/config/dictionaries/en_US.#1' --create-dirs \
      'https://raw.githubusercontent.com/LibreOffice/dictionaries/master/en/en_US.{dic,aff}'
    ```

    This will download two new files

    ```text
    .styles/config/dictionaries
    ├── en_US.aff
    └── en_US.dic
    ```

    **Tip**: The `aff` and `dic` files are text, so if you are not getting the results you expect,
    browsing the dictionary files might be useful.

2. Create a new style guide with a rule to activate the en_US dictionary

    ```sh
    mkdir .styles/ProjectStyle
    cat > .styles/ProjectStyle/Spelling-US.yml <<EOF
    extends: spelling
    level: error
    message: "'%s' is not US English"
    dicpath: .styles/config/dictionaries
    dictionaries:
      - en_US
    EOF
    ```

    **Note**: A style guide is a directory with one or more YAML files.

3. Enable the new style guide in `.vale.ini` by adding the directory name.

    ```ini
    BasedOnStyles = Vale, Readability, write-good, ProjectStyle
    ```

    **Notes**:

    1. Because the new style guide is already present in our `.styles` directory
    it should **not** be added to the `Packages` list. Later on you might make your
    style guide available to other projects by turning it into a Vale package.

    2. A Vale package is a collection of rules that make up a style guide, to be shared
    across multiple projects, and installed via the `vale sync` command.
    More information this Medium [post](https://medium.com/valelint/introducing-packages-1a079ed712f7).

4. Disable the default spell check provided by Vale

   Add the following to your `.vale.ini` file under the correct section (in this case markdown files).

   ```ini
   [*.md]
   Vale.Spelling = NO
   ```

   **Warning**: The white space is important.


Now when we run Vale on our example file we get

```text
 version-control.md
 14:1    error  'artefacts' is not US English      ProjectStyle.Spelling-US
 40:5    error  'Organisations' is not US English  ProjectStyle.Spelling-US
 68:1    error  'repo' is not US English           ProjectStyle.Spelling-US
 76:24   error  'Licenced' is not US English       ProjectStyle.Spelling-US
 78:20   error  'optimised' is not US English      ProjectStyle.Spelling-US
 82:52   error  'repo' is not US English           ProjectStyle.Spelling-US
 84:9    error  'repo' is not US English           ProjectStyle.Spelling-US
 92:5    error  'repo' is not US English           ProjectStyle.Spelling-US
 93:9    error  'repo' is not US English           ProjectStyle.Spelling-US
 98:12   error  'repo' is not US English           ProjectStyle.Spelling-US
 98:55   error  'repos' is not US English          ProjectStyle.Spelling-US
 99:38   error  'repo' is not US English           ProjectStyle.Spelling-US
```

As I prefer to use British English in my writing let's repeat the process for `en_GB`,
(Even if you only plan to en_US it's worth going through this example to understand some
of the differences between dictionaries)

```sh
curl --output '.styles/config/dictionaries/en_GB.#1' --create-dirs \
  'https://raw.githubusercontent.com/LibreOffice/dictionaries/master/en/en_GB.{dic,aff}'
```

```sh
cat > .styles/ProjectStyle/Spelling-GB.yml <<EOF
extends: spelling
level: error
message: "'%s' is not British English"
dicpath: .styles/config/dictionaries
dictionaries:
  - en_GB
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
✔ 0 errors, 0 warnings and 0 suggestions in 1 file.
```

Two things are evident from this:

1. I prefer to use British spelling
2. More importantly, dictionaries can contain different words. For example
   the GB dictionary contains the word repo(s), whereas the US dictionary
   does not. In this case I would add "repo(s)" to the US spelling rule 
   as an ignore list (not the project vocabulary) or by using a filter. More information
   in the [docs](https://vale.sh/docs/topics/styles/#ignoring-non-dictionary-words)

## Get More Vale Feedback

The `.vale.ini` defines a setting [`MinAlertLevel`](https://vale.sh/docs/topics/config/#minalertlevel)
which let's the user decide how annoying Vale will be.

> MinAlertLevel specifies the minimum alert severity that Vale will report.
> The options are “suggestion”, “warning”, or “error” (defaults to “warning”).

Currently our project has MinAlertLevel set to "error" and, 
if you remember from the last post, I was feeling pretty cocky. Vale seemed to like my prose
and was not complaining too much. Let's get some more useful output by setting `MinAlertLevel` to suggestion...

```text
 version-control.md
 1:1     warning     Try to keep the Flesch reading ease score (49.73) above 70.           Readability.FleschReadingEase    
 1:1     warning     Try to keep the Coleman–Liau Index grade (11.03) below 9.             Readability.ColemanLiau          
 1:1     warning     Try to keep the Gunning-Fog index (12.59) below 10.                   Readability.GunningFog           
 1:1     warning     Try to keep the Flesch–Kincaid grade level (10.47) below 8.           Readability.FleschKincaid        
 1:1     warning     Try to keep the LIX score (45.75) below 35.                           Readability.LIX                  
 1:1     warning     Try to keep the SMOG grade (12.54) below 10.                          Readability.SMOG                 
 1:1     warning     Try to keep the Automated Readability Index (9.83) below 8.           Readability.AutomatedReadability 
 3:30    warning     'is adapted' may be passive voice. Use active voice if you can.       write-good.Passive               
 3:30    suggestion  Try to avoid using 'is'.                                              write-good.E-Prime               
 7:1     suggestion  Try to avoid using 'It's'.                                            write-good.E-Prime               
 12:21   suggestion  Try to avoid using 'are'.                                             write-good.E-Prime               
 18:9    suggestion  Try to avoid using 'are'.                                             write-good.E-Prime               
 21:19   suggestion  Try to avoid using 'were'.                                            write-good.E-Prime               
 21:19   warning     'were changed' may be passive voice. Use active voice if you can.     write-good.Passive               
 26:19   suggestion  Try to avoid using 'were'.                                            write-good.E-Prime               
 26:19   warning     'were introduced' may be passive voice. Use active voice if you can.  write-good.Passive               
 26:38   suggestion  Try to avoid using 'is'.                                              write-good.E-Prime               
...
 180:11  warning     'are optimised' may be passive voice. Use active voice if you can.    write-good.Passive               
 180:11  suggestion  Try to avoid using 'are'.                                             write-good.E-Prime               

✖ 0 errors, 51 warnings and 47 suggestions in 1 file.
```

I am not the writer I thought I was and there is still a lot of work to do.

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

