* branch from development into release-2.X.X
* merge master into release-2.X.X to prepare for pull-request into master
* confirm that release-2.X.X is passing all travis tests
* run and update outputs for all tutorials/examples in phoebe2-docs branch corresponding to release
* archive documentation on website to and tag with the release version (see README in website source)
* change, commit, and push any necessary updates to README (version, point to correct version of documentation, etc)
* change, commit, and push `__version__` in `phoebe/__init__.py` 
* change, commit, and push version, description, and download_url in `phoebe/setup.py`
* in `phoebe2-tables/passbands`: run update_list.py, commit changes
* create, merge, and close pull request from release-2.X.X to master
* delete the release-2.X.X branch (should now be merged into master)
* create and publish release in the [release tab](https://github.com/phoebe-project/phoebe2/releases)
* release on pip
  * 
* test pip release in virtualenv
  * 