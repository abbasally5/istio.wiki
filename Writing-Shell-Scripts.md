## TL;DR

Follow [Google's shell style guide](https://google.github.io/styleguide/shell.xml) and all [ShellCheck](https://www.shellcheck.net) rules documented on [the wiki](https://github.com/koalaman/shellcheck/wiki).

## ShellCheck

[ShellCheck](https://www.shellcheck.net) is a static analysis tool for shell scripts.

CircleCI is configured to [run the tool against all shell scripts](https://github.com/istio/istio/blob/master/tools/run_shellcheck.sh) in the istio/istio repository.

Run it locally on a specific shell script:
```bash
docker run -tv "$PWD:/mnt" koalaman/shellcheck:v0.5.0 <relative_path_to_script>
```

Or on all shell scripts:
```bash
docker run -tv "$PWD:/mnt" koalaman/shellcheck-alpine:v0.5.0 /mnt/tools/run_shellcheck.sh
```

Or [install](https://github.com/koalaman/shellcheck#installing) ShellCheck (__v0.5.0__) and run it on a single file:
```bash
shellcheck <path_to_script>
```

Or on all shell scripts:
```bash
tools/run_shellcheck.sh
```

## Style Guide

Many scripts do not currently adhere to [Google's shell style guide](https://google.github.io/styleguide/shell.xml) but future changes should do their best to follow it.
