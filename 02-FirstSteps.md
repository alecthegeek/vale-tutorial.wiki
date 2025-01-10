# First Steps With Vale

__Note__: This content was adapted from the blog post
[Add Vale to Your Project](https://alecthegeek.gitlab.io/blog/2024/05/add-vale-to-your-project/)
by [@alecthegeek](https://www.github.com/alecthegeek).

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

1. Create a **styles** directory and **config** subdirectory (`mkdir -p .styles/config`).

   WARNING: This assumes Vale 3.0 or above. See [here](https://vale.sh/docs/vale-cli/structure/#config)
   for more information on the `config` directory

Test this configuration with `vale ls-config` and if all is correct you should see some JSON output.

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

This will populate the `.styles` directory.

Note: As Vale already comes with the
[`Vale`](https://vale.sh/docs/topics/styles/#built-in-style)
style guide built in,
it does not need to be downloaded and does not appear in the styles directory.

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
│   ├── config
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
└── version-control.md
```

Feel free to examine some of the rule files, notice that
Vale [style rules](https://vale.sh/docs/topics/styles/#overview) are defined
using [YAML](https://www.redhat.com/en/topics/automation/what-is-yaml) format.

We can install more style guides later, or even create some of our own. But for now this is enough to get started.

## Validating a text file

The output from Vale can be a little overwhelming so starting with one file is a good idea:

```sh
vale --no-wrap version-control.md
```

**Hint**: Often the `--no-wrap` option makes the output easier to read, but does not work so well on a narrow terminal.

In the demo project this gives the following output

```text
 version-control.md
 68:1    error  Did you really mean 'repo'?     Vale.Spelling
 79:56   error  Did you really mean 'repo'?     Vale.Spelling
 81:13   error  Did you really mean 'repo'?     Vale.Spelling
 89:9    error  Did you really mean 'repo'?     Vale.Spelling

 ....

 131:62  error  Did you really mean 'repo'?     Vale.Spelling
 138:16  error  Did you really mean 'repo'?     Vale.Spelling
 147:5   error  Did you really mean             Vale.Spelling
                'Hanselman'?
 151:41  error  Did you really mean 'repo'?     Vale.Spelling
 166:44  error  Did you really mean 'repo'?     Vale.Spelling
 174:54  error  Did you really mean 'repo'?     Vale.Spelling

✖ 21 errors, 0 warnings and 0 suggestions in 1 file.
```

