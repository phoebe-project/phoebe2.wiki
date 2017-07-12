* branch from development into release-2.X.X
* merge master into release-2.X.X to prepare for pull-request into master
* confirm that release-2.X.X is passing all travis tests
* run and update outputs for all tutorials/examples in phoebe2-docs branch corresponding to release
* archive documentation on website, tag with the release version, and change default docs (see README in website source)
* change, commit, and push any necessary updates to README (version, point to correct version of documentation, etc)
* change, commit, and push `__version__` in `phoebe/__init__.py` 
* change, commit, and push version, description, and download_url in `phoebe/setup.py`
* in `phoebe2-tables/passbands`: run update_list.py, commit changes
* create, merge, and close pull request from release-2.X.X to master (make sure not to squash or rebase so everyone can be credited with their commits)
* delete the release-2.X.X branch (should now be merged into master)
* create and publish release in the [release tab](https://github.com/phoebe-project/phoebe2/releases)
* update index.rst in phoebe2-docs to point to new release
* create, merge, and close pull request for 2.X.X into master for phoebe2-docs
* release on pip
  * see [pip documentation](https://packaging.python.org/distributing/#semantic-versioning-preferred)
  * make sure you have a ~/.pypirc ([more info](https://wiki.python.org/moin/TestPyPI))
  * make sure you have twine installed (`sudo pip install twine`)
  * build distribution releases (`python setup.py sdist`)
  * upload to test server (`twine upload -r testpypi -u <username> -p <password> dist/phoebe-<VERSION>.tar.gz`)
    * may need to register first (swap upload with register)
  * test installing from test server (see below, but use `pip install -i https://testpypi.python.org/pypi phoebe`)
    * if any problems, you'll need to TEMPORARILY append .rc1 etc to the end of the release tag in setup.py in order to upload a new version to the testpypi server.  MAKE SURE to remove and not commit these changes.
  * upload to pypi server (`twine upload -r pypi -u <username> -p <password> dist/phoebe-<VERSION>.tar.gz`)
  * test installing from pypi server (see below)
* test pip release in virtualenv
  * make sure you have virtualenv installed (`sudo pip install virtualenv`)
  * create temporary virtualenv (`virtualenv ~/.tmpvirtualenv`)
  * activate virtualenv (`source ~/.tmpvirtualenv/bin/activate`)
  * install requirements (`pip install --no-cache-dir numpy scipy astropy`)
     * not sure why the install_requires versions is causing an issue with automatically fetching.  Numpy will always be needed first, though, since it's used for the installation itself.
  * install phoebe from pip (`pip install --no-cache-dir phoebe` or `pip install -i https://testpypi.python.org/pypi --no-cache-dir phoebe` for test version)
  * run tests (or at least confirm that you can import phoebe from within python)
  * leave virtualenv (`deactivate`)
  * delete virtualenv (`rm -rf ~/.tmpvirtualenv`)