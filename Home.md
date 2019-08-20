# Purpose of this repository
The data as contained in this repository is used for [Raptor YouTube playback performance tests](https://wiki.mozilla.org/Performance_sheriffing/Raptor#raptor-youtube-playback). Given that some additional modifications of the code haven't been landed in the upstream repository yet, local patches are getting applied.

This page will explain how to check for updates on the [original test page](https://ytlr-cert.appspot.com/2019/main.html), and update the code for using it with Raptor.

## Check for upstream changes
To check if there are any upstream changes available go to: https://ytlr-cert.appspot.com/2019/main.html. The version of the page is displayed at the very top like ```20190523164643```. If that version is more recent than the last landed change on the ```master``` branch, pick it for downloading.

**Note:** The page is served through a sub path which is equal to the current year. As such make sure to update the above URL accordingly for the update check. Former years won't get updates anymore.

Don't miss to also check the list of commits on https://github.com/youtube/js_mse_eme/commits/master for further details of included changes, whereby code is not always immediately synced between the repository and the live site.

To be sure that the updated source code works correctly with Raptor test, run the ```raptor-youtube-playback``` benchmark through a [try build](https://wiki.mozilla.org/Performance_sheriffing/Raptor#Running_Raptor_on_Try). Therefore just modify the ```test_url``` setting in [raptor-youtube-playback](https://searchfox.org/mozilla-central/source/testing/raptor/raptor/tests/raptor-youtube-playback.ini) to match the above hostname.

Only if the tests on try pass, follow-on with the next steps.

## Download and apply changes
If there were changes to the test harness itself, which provide additional features or bug fixes, it might be worth getting those. As such find the ```Download-Source``` link on that page. Click it to download the latest source.

**Note:** If you need the media files locally, click ```Download-Media-files``` to download them. This is a 14Gb download.

**Important**: If additional videos have been added for testing, the existing set of videos on our mirror host has to be updated first! Otherwise tests would start failing due to missing media files. To inform IT for updating the files crate a bug similar to [bug 1548062](https://bugzilla.mozilla.org/show_bug.cgi?id=1548062).

Once the source code has been downloaded, ensure that you are on the ```master``` branch, and then replace all the files under the eg. ```2019``` sub folder with the archive's content. Run a `git status` to check if new files have to be added, or no longer existing files to be removed. Once fixed, run `git commit -a` to commit all the changes.

Don't forget to include the source code version into the commit message! It will drastically help later in figuring out if new updates are available.

## Update the Raptor branch for deployment
The code on the ```raptor``` branch contains all the modifications, which are necessary to run the playback performance tests in Raptor. As such the branch contains a couple of additional commits. 

Before continuing read and understand the following warning:

**Important**: Be sure of what you land on the ```raptor``` branch, because it is picked-up by the mirror in scheduled intervals. If there are wrongly solved conflicts it can cause all the Raptor tests to fail. As such it is advised to first create your own fork of the repository, and always submit a pull request instead of directly pushing the code changes.

As next switch to the ```raptor``` branch, and rebase its content against the ```master``` branch by running ```git rebase master```. Usually it should just pass, but if there are merge conflicts make sure to correctly resolve those.

Finally push the changes and as best create a pull request for merging those into the original repository.

## Running Tests Locally
If you need to run these tests locally, perform the following - you might want to start with (4):
1. Clone this repo.
1. Start a local web server, i.e. apache2 for linux.
1. Place the cloned code into a location that is accessible to your local server.
1. Download videos with the ```Download-Media-files``` button [from the main page](https://yttest.prod.mozaws.net/2019/main.html) (a 14 Gb download).
1. Extract videos and add them to a folder called ```test-materials``` under ```perf-youtube-playback/2019/``` (they need to be in the same directory as ```main.html```). The path to the video files should be something like ```perf-youtube-playback/2019/test-materials/media/*```.
1. Navigate to ```http://localhost/perf-youtube-playback/2019/main.html``` (or where ever you placed the code).
1. Click ```[raptor] Playback Performance Tests```, then click one of the tests to start the playback.