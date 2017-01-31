# Here are directions to update nussl on PyPI. 

_You need nussl credentials to log into PyPI. Talk to Ethan to get this info._

I followed the directions given at this website: https://hynek.me/articles/sharing-your-labor-of-love-pypi-quick-and-dirty/#let-s-build-already:d8bae530eb95a7e22f77cefac80f6927
Start at the "Let's Build Already!" header and go from there. This guide is a reflection of what's in that webpage.

The gist is to run setup.py to build a distribution locally, and then upload to the PyPI test server and then to the PyPI real server. setup.py is all ready to go, if you need to make changes (e.g., library requirements) the above website is a good resource.

1. First you need to bump the version number locally. This is in nussl/\_\_init\_\_.py (not in version.py!). PyPI will yell at you if you try to upload a version with the same number.

2. Then we build locally. To build the distribution locally, run 

        python setup.py sdist bdist_wheel

    within the top-level folder that you get when you clone from github (i.e., the folder that contains setup.py). You should now see two new build files. Something like nussl-[version]-[pythons, etc].whl, and nussl-[version].tar.gz.

3. Next, you need to set up a ~./pypirc file that contains your credentials to log into the PyPI servers to upload. Set it up as specified in the above webpage.

4. You then upload the package on the test server, to, well, uhh, test it. Run

        python setup.py register -r test

    If this doesn't work, check your ~./pypirc file. This registers nussl for the PyPI test server.

5. Now, you have to "twine" it and upload it. You use those like so:

        twine upload -r test dist/nussl-0.1.2*

    _NOTE: Replace your current version number! Don't just copy and paste this!_ If you don't have twine, you can pip install it. This uploads it to the test server. The new version should be visible at https://testpypi.python.org/pypi/nussl.

6. Test that this works by running:

        pip install -i https://testpypi.python.org/pypi nussl

7. If nothing has blown up so far, great! New we do all of that over again, except for real, on the regular PyPI server. Set up the ~./pypirc file with both Test and PyPI as specified in the webpage above and run:

        python setup.py register
        twine upload dist/nussl-0.1.2*

    Now you should see the new version on the real PyPI server, here: https://pypi.python.org/pypi/nussl. Now it should be pip installable.

8. Test that this works by running:

        pip install -U nussl

    _NOTE: You need the ``-U'' flag or else pip will install from locally cached versions. This forces an update from the PyPI server._

## You did it!!!


