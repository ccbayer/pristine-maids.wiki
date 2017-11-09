Welcome to the pristine-maids wiki!

# Dev Workflow For Theme Changes

* Cut all branches locally from `develop`
* When committing changes, ensure you run `gulp build --production` so that the latest gets compiled
* You must commit the changes made to the `/dist/` folder
* Open a pull request from your branch into the remote `develop` branch.

# Pushing Theme Changes to Staging
* Update the staging theme by opening a PR between `dev` and `staging` branch
* When merged, `WP Pusher` plugin on staging should automatically update the plugin on staging using its Git hook.


 