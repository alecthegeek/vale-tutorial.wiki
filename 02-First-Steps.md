# First Steps With Vale

__Note__: This content was adapted from the blog post
[Add Vale to Your Project](https://alecthegeek.gitlab.io/blog/2024/05/add-vale-to-your-project/)
by [@alecthegeek](https://www.github.com/alecthegeek).

# Vale and It's Important Files

```mermaid
sequenceDiagram
    participant FileToCheck
    actor User
    participant Vale Binary
    participant Vale Config as Vale Config (.vale.ini)
    participant Vale Stylestylesheet as StyleGuides

    User->>Vale Binary: Execute Vale with FileToCheck
    activate Vale Binary
        activate Vale Config
            Vale Config-->>Vale Binary: Load Configuration
            activate Vale Stylestylesheet
                Vale Stylestylesheet-->>Vale Binary: Load style guides
            deactivate Vale Stylestylesheet
        deactivate Vale Config
        FileToCheck-->>Vale Binary: Read file content
        Vale Binary-->>Vale Binary: Analyze file content
        Vale Binary-->>Vale Binary: Apply rules and options
        Vale Binary-->>Vale Binary: Apply stylesheets
        Vale Binary-->>Vale Binary: Execute style checks
        Vale Binary-->>Vale Binary: Check for violations
        alt Violations found
            Vale Binary-->>Vale Binary: Apply output rules and options
            Vale Binary-->>Vale Binary: Format Output
            Vale Binary-->>User: Display violation messages
        else No violations found
            Vale Binary-->>User: Report success
        end
    deactivate Vale Binary
```


## Basic project setup

1. Create a Vale [configuration file](https://vale.sh/docs/topics/config/#config-file),
   by default called `.vale.ini` and located in the root of your project.

   It should have the following content:

   ```ini
    ; Where all the Vale related files live
    StylesPath = .styles

    ; Third party style guides for download
    Packages = write-good, Readability

    ; can be "error', "warning", "suggestion", or "info"
    MinAlertLevel = error

    ; Settings for markdown files
    [*.md]

    ; Which style guides apply to markdown
    BasedOnStyles = Vale, Readability, write-good
    ```

### Download Packages

[Packages](https://medium.com/valelint/introducing-packages-1a079ed712f7) provide
Vale with some pre-written style guides to get started with.
You can see a [list](https://vale.sh/hub/) on the Vale website.

Our config file has added "write-good" and "Readability";
and they must downloaded before they can be used:

Run the command:

```sh
vale sync
```

(an active Internet connection is needed).

This will create and populate the `.styles` directory.

Note: As Vale already comes with the
[`Vale`](https://vale.sh/docs/topics/styles/#built-in-style)
style guide built in,
it does not need to be downloaded and does not appear in the styles directory.

Test this configuration with `vale ls-config` and if all is correct you should see some JSON output.

The project directory tree should look like this:


```text
├── .styles
│   ├── Readability
│   │   ├── AutomatedReadability.yml
│   │   ├── ColemanLiau.yml
│   │   ├── FleschKincaid.yml
│   │   ├── FleschReadingEase.yml
│   │   ├── GunningFog.yml
│   │   ├── LIX.yml
│   │   ├── SMOG.yml
│   │   └── meta.json
│   └── write-good
│       ├── Cliches.yml
│       ├── E-Prime.yml
│       ├── Illusions.yml
│       ├── Passive.yml
│       ├── README.md
│       ├── So.yml
│       ├── ThereIs.yml
│       ├── TooWordy.yml
│       ├── Weasel.yml
│       └── meta.json
├── .vale.ini
└── ... project directories and files ...
```

Feel free to examine some of the rule files, notice that
Vale [style rules](https://vale.sh/docs/topics/styles/#overview) are defined
using [YAML](https://www.redhat.com/en/topics/automation/what-is-yaml) format.

We can install more style guides later, or even create some of our own. But for now this is enough to get started.

## Validating a text file

The output from Vale can be a little overwhelming so starting with one file is a good idea:

```sh
vale --no-wrap wiki/Home.md
```

**Hint**: Often the `--no-wrap` option makes the output easier to read, but does not work so well on a narrow terminal.

In the demo project this gives the following output

<!-- #TODO Add example output -->
```text

```

