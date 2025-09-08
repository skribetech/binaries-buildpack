# Summary

This is a simple buildpack that downloads and installed pre-compiled binaries.
See Scalingo's [documentation](https://doc.scalingo.com/platform/deployment/buildpacks/custom).

# Usage

Tell Scalingo to use the buildpack:
```bash
$ echo "https://github.com/skribetech/binaries-buildpack.git" > .buildpacks
```

List the binaries you want to install:
```bash
$ echo "https://github.com/appsignal/appsignal-wrap/releases/download/v0.3.0/x86_64-unknown-linux-gnu.tar.gz" >> extra_binaries.txt
```

The buildpack will download and extract the binaries in the `bin` directory.
