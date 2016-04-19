nussl's documentation in generated using [Sphinx](http://www.sphinx-doc.org/en/stable/index.html) and hosted using this repository's [Github Pages](https://pages.github.com/). It can be seen at http://interactiveaudiolab.github.io/nussl/

The following steps will guide you through updating the documentation:

1. Pull all desired changes into the master branch. This includes changes to the code that are already automatically documented based on docstrings and any manual changes to the documentation itself.
    * If any scripts or examples were added that need to be documented, Add an autodoc page for them. 
    * For a script called example.py create a file called example.rst in documentation/src, and add this code to insert all docstrings into the page:

            Example Class
            =============
            .. automodule:: Example
                :members:
                :undoc-members:
                :show-inheritance:
 
    * For example code, create a file in documentation/examples called example_demo.rst and add the following to insert the full demo into the page:
            
            Example example
            ===============
            .. literalinclude:: ../../Demos/demo_Example.py

2. Once all needed code is committed to the master branch, switch to the gh-pages branch 

        git checkout gh-pages

3. Pull changes from master to the gh-pages branch

        git pull origin/master

3. Navigate to the documentation folder and generate the sphinx documents. 

        cd documentation
        make html
4. Commit all changes to the gh-pages remote branch

        git commit origin gh-pages
5. Done! Review your changes at http://interactiveaudiolab.github.io/nussl/