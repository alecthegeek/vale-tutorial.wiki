# Installation Options

* Package Managers (be careful of versions)

* Container [images](https://github.com/alecthegeek/vale-tutorial)
  provided by project

* Single Go binary

    * Easy to add to your own container image or install manually e.g.

      ```dockerfile
      COPY --from=jdkato/vale /bin/vale /usr/local/bin
      ```

* Build from sources

Consult the [fine manual](https://vale.sh/docs/install) for more information

Note: This content assumes a modern version of Vale (as of early 2025)

Test Install

```sh
vale --version   # Should be release 3.8 or above
vale --help
```

