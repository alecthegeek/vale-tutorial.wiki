# Other Topics, Beyond the Basics

Vale has a number of more adavnced topics that are beyond the scope of this
workshop because of lack of time. For example:


* Change the Level of Vale Feedback

    The `.vale.ini` defines a setting [`MinAlertLevel`](https://vale.sh/docs/topics/config/#minalertlevel)
    which let's the user decide how annoying Vale will be.

    > MinAlertLevel specifies the minimum alert severity that Vale will report.
    > The options are “suggestion”, “warning”, or “error” (defaults to “warning”).

    Currently our project has MinAlertLevel set to "error" and, 
    if you remember from the last post, I was feeling pretty cocky. Vale seemed to like my prose
    and was not complaining too much. Let's get some more useful output by
    setting `MinAlertLevel` to suggestion...

    ```text
    <!-- #TODO Add exmaple Vale report -->
    ```


* [Configuration only](https://vale.sh/docs/keys/packages#config-only) packages

* The [`sequence`](https://vale.sh/docs/checks/sequence) check: "... aims to support grammar-focused rules"

* [Script](https://vale.sh/docs/checks/script) based rules

* [TokenIgnores](https://vale.sh/docs/keys/tokenignores) and other methods of excluding certain markup from Vale's checking

* [Configuration Only](https://vale.sh/docs/keys/packages#config-only) Style Packages.

* Integration with your IDE or editor using [LSP](https://vale.sh/docs/guides/lsp) integration.
  In Neovim this can be installed via Mason
  or via the [Marketplace](https://marketplace.visualstudio.com/items?itemName=ChrisChinchilla.vale-vscode) in VS-Code


**Note**: This is not a complete list of Vale related topics, consult the documentation or perform a web search for
more resources.

