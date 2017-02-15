* confirm that branch is passing all travis tests
* run and update outputs for all tutorials/examples in phoebe2-docs branch corresponding to release
* archive documentation on website to and tag with the release version
* change, commit, and push any necessary updates to README (version, point to correct version of documentation, etc)
* change, commit, and push `__version__` in `phoebe/__init__.py` 
* change, commit, and push version, description, and download_url in `phoebe/setup.py`
* create necessary subdirectories (ie `passbands/__version__`) in the phoebe2-tables repository
* in `phoebe2-tables/passbands/__version__`: copy passband tables, run update_list.py, commit changes
* create and publish release in the [release tab](https://github.com/phoebe-project/phoebe2/releases)
* release on pip
