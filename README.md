# homebrew-tap

Homebrew formulae for tools built in [tnn](https://github.com/tnn)'s repositories.

```sh
brew install tnn/tap/jdentifiers
```

| Formula | Source |
|---|---|
| `jdentifiers` | [tnn/jdentifiers](https://github.com/tnn/jdentifiers): the `jdentifiers` CLI, a GraalVM native binary |

This tap depends on each project's GitHub Releases. The projects never write here; formulae are updated by hand when
a release is out.

## Updating jdentifiers

After `tnn/jdentifiers` has released `vX.Y.Z` (its `docs/RELEASING.md`), skipping pre-releases:

1. Check the binaries were built by its release workflow, and get their checksums:

   ```sh
   v=X.Y.Z
   gh release download "v$v" -R tnn/jdentifiers -D "/tmp/jdentifiers-$v"
   (cd "/tmp/jdentifiers-$v" && sha256sum -c checksums.txt)
   for f in "/tmp/jdentifiers-$v"/*.tar.gz; do gh attestation verify "$f" -R tnn/jdentifiers; done
   cat "/tmp/jdentifiers-$v/checksums.txt"
   ```

2. In `Formula/jdentifiers.rb`, set `version` and the four `sha256` values, each next to the URL of its tarball. The
   first time, create the file from the template below.
3. Test, then commit and push to `main`:

   ```sh
   brew install --formula tnn/tap/jdentifiers || brew upgrade tnn/tap/jdentifiers
   brew test tnn/tap/jdentifiers
   brew audit --strict tnn/tap/jdentifiers
   git commit -am "jdentifiers $v" && git push
   ```

   `brew` reads the tap from its own clone (`$(brew --repository)/Library/Taps/tnn/homebrew-tap`), so either edit
   there or `brew tap --force tnn/tap` after pushing.

### Formula template

```ruby
class Jdentifiers < Formula
  desc "Decode, check and generate jdentifiers ID, LID and GID values"
  homepage "https://github.com/tnn/jdentifiers"
  version "X.Y.Z"
  license "Apache-2.0"

  on_macos do
    on_arm do
      url "https://github.com/tnn/jdentifiers/releases/download/v#{version}/jdentifiers-#{version}-darwin-arm64.tar.gz"
      sha256 "SHA256"
    end
    on_intel do
      url "https://github.com/tnn/jdentifiers/releases/download/v#{version}/jdentifiers-#{version}-darwin-x86_64.tar.gz"
      sha256 "SHA256"
    end
  end

  on_linux do
    on_arm do
      url "https://github.com/tnn/jdentifiers/releases/download/v#{version}/jdentifiers-#{version}-linux-arm64.tar.gz"
      sha256 "SHA256"
    end
    on_intel do
      url "https://github.com/tnn/jdentifiers/releases/download/v#{version}/jdentifiers-#{version}-linux-x86_64.tar.gz"
      sha256 "SHA256"
    end
  end

  def install
    bin.install "jdentifiers"
  end

  test do
    assert_match "jdentifiers #{version}", shell_output("#{bin}/jdentifiers --version")
    assert_match "node       10 bits = 42", shell_output("#{bin}/jdentifiers explain 0ccc07b81c02a000")
  end
end
```
