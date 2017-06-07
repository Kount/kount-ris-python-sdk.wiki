Welcome to the kount-ris-python-sdk wiki!

# Kount Python RIS SDK #

Contains the Kount Python SDK, tests, and build/package routines.

## What is this repository for?

    Contains sources, tests, and resources for the Kount Python SDK
    SDK version: 1.0.0
    Python 2.7.13 and 3.5.3, 3.6.1 

How do I get set up?  

`pip install kount_ris_sdk`  

or
   1. Clone the repository
   2. Dependencies
        * requests

        // only for python 2.7.13, uncomment them in [requirements.txt](https://github.com/Kount/kount-ris-python-sdk/blob/master/requirements.txt):

        * enum
        * pathlib


install all dependencies from [requirements.txt](https://github.com/Kount/kount-ris-python-sdk/blob/master/requirements.txt)
 with

`pip install -r requirements.txt`

How to build the SDK and run integration & unit tests in root directory?


    pytest tests
    python3 -m tests.test_api_kount
    python2 -m tests.test_ris_test_suite
    python -m  tests.test_basic_connectivity

__if the real salt is in class Khash, all tests in tests/test_khash.py will be executed:__
```
~/Kount$ python3.5 -m pytest tests
=============== test session starts =============================
platform linux -- Python 3.6.1, pytest-3.1.0, py-1.4.33, pluggy-0.4.0
metadata: {'Platform': 'Linux-4.10.0-21-generic-x86_64-with-Ubuntu-17.04-zesty', 'Plugins': {'html': '1.14.2', 'metadata': '1.5.0'}, 'Packages': {'py': '1.4.33', 'pytest': '3.1.0', 'pluggy': '0.4.0'}, 'Python': '3.6.1'}
rootdir: /home/dani/Kount, inifile:
plugins: metadata-1.5.0, html-1.14.2
collected 63 items 

tests/test_address.py ...
tests/test_api_kount.py ...s...
tests/test_basic_connectivity.py .....
tests/test_inquiry.py .
tests/test_khash.py ...ss....ss
tests/test_payment.py ..
tests/test_ris_test_suite.py .............
tests/test_ris_validation_exception.py ........
tests/test_ris_validator.py ...
tests/test_validation_error.py ........
tests/test_xml_to_dict.py .
tests/test_xmlparser.py .

======= 58 passed, 5 skipped in 36.68 seconds ==========================================================

~/Kount$ coverage run -m unittest discover tests
~/Kount$ coverage report --include=.py, kount/.py, kount/util/.py 

```

| Name                   |Stmts  | Miss |Excluded|Coverage|
|:----------------------:|:------|:-----|:-------|:-------|
| kount/client.py        |  48   |   4  | 0      | 92%    |
| kount/inquiry.py       | 123   |  14  | 0      | 89%    |
| kount/request.py       | 165   |  50  | 0      | 70%    |
| kount/response.py      |  86   |  37  | 0      | 57%    |
| kount/ris_validator.py | 105   |  13  | 0      | 88%    |
| kount/settings.py      |  13   |   0  | 0      | 100%   |
| kount/util/__init__.py     |  0   |   0  | 0      | 100%   |
| kount/util/address.py     |  17   |   0  | 0      | 100%   |
| kount/util/cartitem.py     |  17   |   0  | 0      | 100%   |
| kount/util/khash.py     |  56   |   8  | 0      | 100%   |
| kount/util/payment.py     |  45   |   1  | 0      | 100%   |
| kount/util/ris_validation_exception.py     | 19   |   2 | 0      | 100%   |
| kount/util/risexception.py     |  8 |   80  | 0      | 0%   |
| kount/util/validation_error.py     |  36   |   0  | 0      | 100%   |
| kount/util/xml_dict.py     |  8  |   0  | 0      | 100%   |
| kount/util/xmlparser.py     |  33   |   0  | 0      | 100%   |
| **TOTAL**   |  **787**   |   **139** | **0**  | **82%**  |

or generate **detailed html coverage** in folder ~htmlcov with:
```
~/Kount$ coverage  html --include=*.py, kount/*.py kount/util/*.py
```

### Setting up IDE projects
* Komodo IDE/Edit, Scite, Visual Studio - have automatic python integration

### Who do I talk to?

    Repo owner or admin
    Other community or team contact

**TODO** _A project that exists as an aid to the `Python Packaging User Guide [pip - link](<https://kount_ris_sdk.python.org>)_

