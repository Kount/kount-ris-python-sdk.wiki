Generating the documentation for Read the Docs
=========================================================

How to generate beautiful technical documentation
------------------------------------------------------------------

Convert documentation written as plain text files into beautiful HTML documentation using a tool called Sphinx.

#. Installing Sphinx
#. follow the steps from `readthedocs <http://docs.readthedocs.io/en/latest/getting_started.html>`_
#. `webhook-creation <http://docs.readthedocs.io/en/latest/webhooks.html#webhook-creation>`_

After this  within a few seconds your code will automatically be fetched from your public repository, and the documentation will be built. 
Read the Docs will host multiple versions of Kount code in urls like:
 
#. http://kount-ris-sdk.readthedocs.io/
#. http://kount-ris-sdk.readthedocs.io/en/latest/

Generate the documentation locally and preview:
-------------------------------------------------------------

1. download this `repository <https://github.com/Kount/kount-ris-python-sdk/wiki/>`_

2. generate the html doc:

::

  ~/Kount/kount-ris-python-sdk.wiki&html clean
  Removing everything under '_build'...
  ~/Kount/kount-ris-python-sdk.wiki$ make html
  Running Sphinx v1.6.2
  making output directory...
  loading pickled environment... not yet created
  building [mo]: targets for 0 po files that are out of date
  building [html]: targets for 21 source files that are out of date
  updating environment: 21 added, 0 changed, 0 removed
  The default fake salt set. Required actual one from Kount.  No module named local_settings                                                                                                                  
  reading sources... [100%] util                                                                                                                                                                              
  ~Kount/kount-ris-python-sdk.wiki/Making-requests-to-the-Kount-RIS.rst:126: WARNING: Document may not end with a transition.
    ...
    looking for now-outdated files... none found
    pickling environment... done
    checking consistency... done
    preparing documents... done
    checking consistency... done
    preparing documents... done
    writing output... [100%] util                                                                                                                                                                               
    generating indices... genindex py-modindex
    highlighting module code... [100%] kount.util.address                                                                                                                                                       
    writing additional pages... search
    copying images... [100%] images/data-collector.png                                                                                                                                                          
    copying static files... done
    copying extra files... done
    dumping search index in English (code: en) ... done
    dumping object inventory... done
    build succeeded, 34 warnings.
    Build finished. The HTML pages are in _build/html.
    

The warnings are mostly because of the pylint requirements and better code readability. You can ignore them.
If a new rst file is created, it must be included in some *toctree* - like the others in **index.rst**.
Same for new modules. Other documentation related file is **conf.py** - theme, authors, etc.

