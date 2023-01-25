# How to publish a release of[libre-wsdl4j](https://github.com/librewsdl4j/libre-wsdl4j) to Maven Central

## First, make sure you have a JIRA account

If you don't already have a Sonatype JIRA login, then [register to create a new account](https://issues.sonatype.org/secure/Signup!default.jspa). You will use your username and password to sign files and upload them to the OSSRH Repository.

Currently, andreasrosdal is the only users authorized to publish new releases. If you'd like to help us publish releases, let us know. This repository wouldn't exist without the generous help of newcomers. New contributors are welcome. :)

## Second, create and publish your public pgp key

1. install `gpg2` and make sure it is on your `PATH`
2. If you don't already have a key, create a key with:

	```sh
	gpg2 --gen-key
	```

	Use your email and full name and a secure passphrase.

3. Get the ID for your public key.

	```sh
	gpg2 --list-keys
	```

	Will show you a list of your keys and their IDs. For example, my key ID is `3806A4CD`.

4. Upload your public key to a keyserver. For example:

	```sh
	gpg2 --keyserver hkp://pool.sks-keyservers.net --send-keys 3806A4CD
	```

	... where `3806A4CD` is the ID of your public key. It will take 5-30 minutes for the key to become available on the server.

6. Create a local settings file so that the maven gpg plugin can use your key to sign files. For example, make a file at `~/.m2/settings.xml` with [similar contents to this example](https://gist.github.com/bengolder/0239819c38a3c89d5eaac49b5e791cfc) and replace the example JIRA login information and gpg passphrase with your JIRA login and gpg passphrase.

## Third, update the version and tag the release

**Note that all version number changes should follow [Semantic Versioning 2.0.0](http://semver.org/#semantic-versioning-200)**

`<version>` represents the version that is to be released.

`<next-version>` represents the placeholder version until next release.

Update all the `pom.xml` files to remove `-SNAPSHOT` from the version. For example, if our current version is `1.0.0-SNAPSHOT` then `<version>` is `1.0.0`.

```sh
mvn versions:set -DnewVersion=<version>
```

Edit `README.md` to reflect this new version change.

Commit your changes, then add a tag with the new version number.

```sh
git tag <version>
```

Push the tag to Github

```sh
git push origin --tags
```

## Publish the release

Assuming you have the repository installed and you're able to build it successfully, there are only two more steps.

First, make a staging release

```sh
mvn clean deploy
```

If this runs without errors, go to https://oss.sonatype.org/#stagingRepositories to review the staging release (you will need to login with your JIRA account). If everything looks good, you can publish the release with:

```sh
mvn nexus-staging:release
```

Congrats! If you made it through this step, then you've successfully published a release of libre-wsdl4j!

## Wrap up: update to the new working version

Finally, update all the `pom.xml` files once again and increment the version number (with `-SNAPSHOT`). For example, if `<version>` is `1.0.0` then `<next-version>` could be `1.0.1-SNAPSHOT`.

```sh
mvn versions:set -DnewVersion=<next-version>
```

Then update Credits in Readme.md.

Publish the new release in github: https://github.com/LibrePDF/OpenPDF/releases

**Commit and push these changes and you're done!!**