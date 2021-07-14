# Testing a Source Release

Apache Annotator (incubating) follows Apache Software Foundation policy<sup>[1]</sup> for releases. This page documents the process for testing releases.

[1]: http://www.apache.org/legal/release-policy.html

## Obtaining a Release Candidate

Create a directory to store the files and set it as the current working directory:

``` shell-session
$ mkdir /tmp/annotator
$ cd /tmp/annotator
```

Download the release candidate tarball and its associated signatures and checksums:

``` shell-session
$ curl -O https://dist.apache.org/repos/dist/dev/incubator/annotator/source/X.Y.Z/rc.N/apache-annotator-X.Y.Z-rc.N-incubating.tar.gz
$ curl -O https://dist.apache.org/repos/dist/dev/incubator/annotator/source/X.Y.Z/rc.N/apache-annotator-X.Y.Z-rc.N-incubating.tar.gz.asc
$ curl -O https://dist.apache.org/repos/dist/dev/incubator/annotator/source/X.Y.Z/rc.N/apache-annotator-X.Y.Z-rc.N-incubating.tar.gz.sha256
$ curl -O https://dist.apache.org/repos/dist/dev/incubator/annotator/source/X.Y.Z/rc.N/apache-annotator-X.Y.Z-rc.N-incubating.tar.gz.sha512
```

Substitute cURL for any tool of your choice, such as wget.

## Verifying the Authenticity of a Release Candidate

Release managers sign the releases and publish PGP public keys for verifying the signatures. Import the keys into the local keychain:

``` shell-session
$ curl -L https://apache.org/dist/incubator/annotator/KEYS | gpg --import -
```

Verify the release signature:

``` shell-session
$ gpg --verify apache-annotator-*.tar.gz.asc
```

The output of this command should say that the signature is good and list the name, email address, and key of the release manager. If anything looks incorrect, please notify the mailing list. The release managers are aware that their keys are not strongly connected to a web of trust and are working to resolve that in the future.

Verify the release checksums:

``` shell-session
$ sha256sum --check apache-annotator-*.tar.gz.sha256
$ sha512sum --check apache-annotator-*.tar.gz.sha512
```

## Verifying the Contents of a Release Candidate

The Apache Annotator (incubating) project distributes release tarballs that are shallow clones of the git source control repository, making it easy to verify that the release contents contain the correct code.

Unpack the tarball and change the current working directory to be that of the unpacked source:

``` shell-session
$ tar xzf apache-annotator-X.Y.Z-rc.N-incubating.tar.gz
$ cd apache-annotator-X.Y.Z-incubating
```

Check that the remote repository is correctly configured:

``` shell-session
$ git remote show origin
```

The output should show the repository as `https://github.com/apache/incubator-annotator.git` and a single, local branch tracking a remote branch of the same name. Both branches should be named for the minor version of the release, e.g. "vX.Y.x".

Check that the current commit is correctly tagged:

``` shell-session
$ git describe
```

The output should say "vX.Y.Z-rc.N" exactly, with no additional suffixes.

Fetch the full history of the release candidate tag:

``` shell-session
$ git fetch --unshallow origin tag vX.Y.Z-rc.N
```

Check the output to ensure that the remote tag is not rejected. If the remote tag is rejected it means that the local tag does match the remote tag. Notify the failing list of any issues.

Check that the working directory is clean, containing only the files under version control:

``` shell-session
$ git status --ignored
```

The output should include "nothing to commit, working tree clean".

## Verifying the Correctness of the Source Release

Source releases should build and pass all automated tests:

``` shell-session
$ make check
```

Inspect the output for any errors or failures and bring any issues to the mailing list.

## Verifying the License Notifications of the Source Release

Releases should include LICENSE and NOTICE files that follow the conventions of Apache Software Foundation projects. As the project is still under incubation, releases should also contain a DISCLAIMER-WIP file. Despite the work-in-progress disclaimer, it is the intention of the project to fully adhere to Apache Software Foundation policy.

Help ensure that the project is adhering to policy by using the Apache Rat<sup>[2]</sup> tool to check license headers (replacing the path to the Apache Rat file as appropriate):

``` shell-session
$ java -jar ~/.local/share/apache-rat-0.13.jar -E .ratignore -d .
```

Raise any issues or questions on the mailing list.

[2]: https://creadur.apache.org/rat/ "Release Audit Tool"

## Finishing Up

Delete the `/tmp/annotator` directory to remove all files that result from following these instructions. Submit your vote on the mailing list thread to approve or disapprove of the release. Voting participation is greatly appreciated by the community.
