Dependencies should be updated in `setup.py` and `requirements.*.in`, we have `make` commands that turn these into `requirements.*.txt` files for our deployment modes

Dependencies should also be updated for the CI, we use https://github.com/pulp/plugin_template to manage the CI

Example to upgrade `pulpcore`:
* Change the version pinned in `setup.py`
* Run `make requirements/no-pip-upgrade` to update all the `requirements/requirements.*.txt` files (without asking `pip` for the latest version of any deps)
* Update the `pulp/plugin_template` repo, `plugin_template` and `galaxy_ng` dirs should share same parent dir
* Edit `template_config.yml` within `galaxy_ng` repo, then run `./plugin-template --github galaxy_ng` from the root of the `pulp/plugin_template` repo, which will regenerate all the CI files inside `galaxy_ng`
