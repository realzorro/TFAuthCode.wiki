Keeping up to date

If you're using a particular branch or the development version ("master" branch) of MediaWiki, picking up the latest changes is relatively easy. Change into your MediaWiki clone directory and issue this command:

git pull

All of the latest changes for the branch you are using will be applied.

The new version of core may require newer versions of extensions and skins, so you must go into each extension and skin directory and update it with a command like git pull --recurse-submodules.

You also need to update vendor/ with any newer versions of required libraries. This often means running the following Composer command, but see [#Fetch external libraries](https://www.mediawiki.org/wiki/Download_from_Git#Fetch_external_libraries) above for more details:

composer update --no-dev

After updating/upgrading the code and required libraries you should run the MediaWiki [update.php](https://www.mediawiki.org/wiki/Special:MyLanguage/Manual:update.php) command-line script to update database tables as needed:

php maintenance/update.php

If you use [MediaWiki-Vagrant](https://www.mediawiki.org/wiki/MediaWiki-Vagrant), it offers a single command, vagrant git-update, that performs all these steps.

Switching to a different version

Each of our versions are tracked as branches or tags. In order to switch to a different version (for example from the master branch to a different branch or tag), [checkout](https://git-scm.com/book/en/v2/Git-Branching-Basic-Branching-and-Merging) the particular branch or tag you want from within your MediaWiki clone directory:

git checkout <branch_name>

or

git checkout <tag_name>

The changes will be applied automatically and you will be all set to go.
Using Git to download MediaWiki extensions

    [List of extensions in git](https://gerrit.wikimedia.org/r/admin/repos/q/filter:mediawiki+extensions)

Download an extension

    In the next commands, replace ‎<EXT> with the name of the extension you want to download, without spaces. For [Extension:TitleKey](https://www.mediawiki.org/wiki/Special:MyLanguage/Extension:TitleKey), it wo

