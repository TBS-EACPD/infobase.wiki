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