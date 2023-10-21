

# During Development of V5
To avoid accidentally overwriting V4 on NPM while we are developing V5, we have temporarily renamed the package to `vxflw-early-access`. See the NPM project at: https://www.npmjs.com/package/vxflw-early-access

Follow these steps to release a new version of the package.

For now, we are releasing `alpha` versions.

## Prerequisites

1. You need write access to this repository, so the release script can create a new tag and publish to GitHub. Your GitHub user name must be listed under: https://github.com/vexflow/vexflow/settings/access 
1. Set up SSH Keys (TODO: elaborate on this point.)
1. Get a **personal access token** for GitHub, with the **repo** scope options all checked.
    See: https://github.com/settings/tokens/new?scopes=repo&description=release-it

    After you create the token, you can check this page to see that the access token exists: https://github.com/settings/tokens

    This token allows release-it to automatically push to GitHub.

1. Add this GitHub token to your Bash profile: `export GITHUB_TOKEN="xxxxxxxxx..."` Open a new shell to make sure this works:
    ```
    $ echo $GITHUB_TOKEN
    < it should print out your token, which looks like ghp_xxxxxxxxxxxxxxxxxx >
    ```
1. You need to be a collaborator on the [NPM project](https://www.npmjs.com/package/vxflw-early-access). Make sure your NPM user name is listed under **Collaborators**.
1. Set up [2FA for NPM](https://docs.npmjs.com/configuring-two-factor-authentication). Use a two-factor authentication app like Authy to generate a one-time password whenever NPM requests one.
1. Log in to NPM.

    ```
    $ npm login
    < paste your one time password >

    $ npm whoami
    < this should show your NPM user name >
    ```
1. **IMPORTANT**: Clone the https://github.com/vexflow/vexflow repository directly to a new directory. Do not use your personal fork (even if `upstream` is set to this repository). The `release-it` script works best when `origin` is set to `git@github.com:vexflow/vexflow.git`. Once you have cloned the repo, you can make all future releases from this directory.

    ```
    $ mkdir vexflow-release

    $ cd vexflow-release

    $ git clone git@github.com:vexflow/vexflow.git .

    $ git remote show origin

    * remote origin
      Fetch URL: git@github.com:vexflow/vexflow.git
      Push  URL: git@github.com:vexflow/vexflow.git
      HEAD branch: main
      Remote branch:
        main tracked
      Local branch configured for 'git pull':
        main merges with remote main
      Local ref configured for 'git push':
        main pushes to main (up to date)
    ```
1. Build and test VexFlow. Make sure it is bug free! 😊
1. OK, are we ready to release a new version? Let's get started...

## Release Steps

1. `cd vexflow-release/`
1. `npm ci`
1. If you're unsure about this process, you can first do `grunt release:dry-run:alpha`. Adding the `dry-run` tag will walk you through the process without doing anything.
1. If you're ready to release a new alpha, do this:

    ```
    grunt release:alpha
    ```
1. It will run the build, and eventually ask you some questions. In particular, you will need to launch your 2FA app and paste in your one time password for NPM. Here is an example from an alpha release:

    ```
    ? Publish vxflw-early-access@alpha to npm? Yes
    ? Please enter OTP for npm: 12345678
    ? Commit (Release VexFlow 5.0.0-alpha.3)? Yes
    ? Tag (5.0.0-alpha.3)? Yes
    ? Push? Yes
    ? Create a pre-release on GitHub (5.0.0-alpha.3)? Yes
    $ grunt v309:remove
    Running "v309:remove" (v309) task
    rm 'releases/vexflow-min.js'
    rm 'releases/vexflow-debug.js'

    Done.
    $ echo Successfully released vxflw-early-access 5.0.0-alpha.3 to https://github.com/vexflow/vexflow
    Successfully released vxflw-early-access 5.0.0-alpha.3 to https://github.com/vexflow/vexflow
    🔗 https://www.npmjs.com/package/vxflw-early-access
    🔗 https://github.com/vexflow/vexflow/releases/tag/5.0.0-alpha.3
    🏁 Done (in 65s.)
    Removing build/ folder...
    Enumerating objects: 3, done.
    Counting objects: 100% (3/3), done.
    Delta compression using up to 8 threads
    Compressing objects: 100% (2/2), done.
    Writing objects: 100% (2/2), 275 bytes | 275.00 KiB/s, done.
    Total 2 (delta 1), reused 0 (delta 0), pack-reused 0
    remote: Resolving deltas: 100% (1/1), completed with 1 local object.
    To github.com:vexflow/vexflow.git
       5ef40369..caea05cb  main -> main
    ```
## Notes
* Take a look at the `Gruntfile.js` at the release code. Search for the section beginning with `grunt.registerTask('release'`
* If the release fails somewhere in the middle, don't worry! We can always manually release to GitHub and NPM (after bumping the patch version  number).
* The release might not complete if it cannot access the `GITHUB_TOKEN` properly. You can try running the release with this command. Replace XXXXXXXX with your personal access token:
    ```
    GITHUB_TOKEN=XXXXXXXX grunt release:dry-run:alpha
    ```
