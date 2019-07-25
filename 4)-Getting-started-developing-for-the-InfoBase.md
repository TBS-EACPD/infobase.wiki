## Developing for the InfoBase

* To activate our project git hooks, run `sh dev_scripts/init_hooks.sh`. This is a one time thing in a fresh clone of the repo, the hooks will keep themselves up to date on merges and rebases after this
  * the most important hook is the pre-push hook. Non-public branch names start with a double underscore (__), and the pre-push hook prevents you from pushing them to the default `origin` remote by accident
* Keep at least 5 terminal windows open (or one window tmux'ed in to five regions)
  * One for a web server (running `npm run serve-loopback` in the background)
  * One for a local copy of the mongo database (running `mongod --config /usr/local/etc/mongod.conf` in the background)
  * One running the backend (from `InfoBase/server` run `npm run populate_db` and then `npm run start` which will keep running the background)
  * One for a build script (running on watch, but regularly checked for linter warnings and webpack errors)
  * One for active use with git, npm, grep, etc. 
    * **OR** just install tmux and run `sh dev_script/infobase_tmux_init.sh`, it starts everything up for you
* Use Chrome for prototyping; the Chrome dev tools are still the most friendly option
* Testing in IE (still the primary target platform) and on mobile
  * How?
    * switch your server from `npm run serve-loopback` to `npm run serve`
    * get your Mac's IP address (Wifi on menu-bar -> Open network preferences -> should find address displayed in top half of screen)
    * connect your windows laptop/mobile device to the same network as your Mac
    * visit `http://<Mac's IP>:8080/build/InfoBase/index-eng.html#start` from your target device
  * Alternatively, if the branch you aim to test has been whitelisted in our CI scripts, then you can visit and share a dev link at `https://dev.ea-ad.ca/<branch name>/index-eng.html#start`. As long as all tests are passing, these dev links are updated whenever you push to their corresponding remote branches! ... it is important that the branch name be URL safe/valid 
  * Regularly test in IE and mobile to make sure you're not using unsupported technology and that your CSS displays as expected cross-platform! If you're using a piece of web technology you haven't used before, check its MDN page's support grid, or look it up on [caniuse.com](https://caniuse.com/) (support in IE 11 and all modern browsers is sufficient)

## Production deployment

*Probably out of date as of Summer 2019*

Pre-requisites: Everything needed to develop the InfoBase **and** the LastPass CLI. Also access to the relevant LastPass account.

Deploying to prod:
* Make sure you're on a fully merged, up-to-date, and deployment-ready version of master
* In project root, run `sh deploy_build_scripts/prod_deploy_script.sh`, input the LastPass password when prompted (will require multiple inputs, that's not a bug)
  * If a deploy is made in error, or is somehow broken, you can roll back to the previous deploy by running `sh deploy_build_scripts/prod_rollback_script.sh`. The only version available for rollback is the version that was live prior to the most recent deploy; running the roll back script multiple times will do nothing to save you if the previous version is also bad!

Other notes:
* Deploy life-cycle
  * There are three directories on our production google bucket: one for staging, one for prod, and one for the rollback version. The deploy script follows these steps:
    1) run a prod build locally, push these files (relatively slowly) to the bucket's staging dir
    2) within the bucket, copy the current prod dir over the rollback dir
    3) within the bucket, copy the current staging dir over the prod dir
  * copying within the bucket is far faster than pushing to the bucket from a dev machine (meaning the production site is unstable for a much shorter period), and also has a much smaller chance to ever be interrupted part-way. 
* CORS:
  * The app needs to make cross domain requests. This must be allowed on both ends
    * client: `fetch` api with `{ mode: "cors" }` 
    * server: setting cors on the bucket [exactly as in this SO answer](https://stackoverflow.com/questions/43109327/cors-setting-on-google-cloud-bucket)
  * The cors config is in a json file in the deploy_build_scripts/ dir, but it doesn't need to be reapplied unless we switch to a fresh google bucket or when the cors config gets edited