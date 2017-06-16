## Integration tests
1. test_ris_test_suite.py
1. test_basic_connectivity.py
1. test_api_kount.py

The Kount RIS Python SDK comes with a suite of integration tests, covering the various request modes and service behavior. Some of the internal SDK functionality is also covered by those test cases.  

Each Kount client, upon negotiating an NDA, is going to receive the following configuration data:
* RIS server URL
* Merchant ID
* API key
* SALT phrase used in encrypting sensitive data.

### Setting SALT phrase

In order to run the set of integration tests, it is required to correctly set the SALT phrase in **Khas class**. Feel free to set as a system variable, put it in local_settings.pt /Django users/, etc. Configure it in settings.py
```
class Khash(object):
    """
    Uninstantiable class constructor.
    Class for creating Kount RIS KHASH encoding payment tokens.
    """
    iv = SALT
```

If the default salt replaced with the correct one, all tests in run test_khash.py will be executed. Else the integration tests with salt will fail with
```
ValueError: Configured SALT phrase is incorrect.
```
They easily can be skipped because the __@unittest.skipIf__.
```
class TestKhash(unittest.TestCase):
    "Khash class test cases"
    def setUp(self):
        self.k = Khash
        self.list_for_hash = ["4111111111111111", '5199185454061655',
                              4259344583883]
        self.expected = ['WMS5YA6FUZA1KC', '2NOQRXNKTTFL11', 'FEXQI1QS6TH2O5']
        self.merchant_id = '666666'

    @unittest.skipIf("fake salt" in Khash.salt, "Please, configure the salt in kount.settings "
                     "with salt from Kount")
    def test_token_valid(self):
        ...
```

Within the test suite /_tests/test_basic_connectivity.py_/, there's a test class named `TestBasicConnectivity`. Inside, there are two test cases, expecting predefined results (check the [[Predictive Response|Predictive-Response]] section). This class can easily be edited with your personal merchant data in order to test correct connectivity to the RIS server.  
Fields that need to be modified are:
* MERCHANT_ID
* URL_API
* TIMEOUT # request timeout in seconds
* RAISE_ERRORS # if  True - raise errors instead of logging with **logger.error**

### unit tests:
1. test_address.py
1. test_payment.py
1. test_inquiry.py
1. test_ris_validation_exception.py
1. test_ris_validator.py
1. test_validation_error.py
1. test_xmlparser.py
1. test_khash.py
1. json_test.py - example data from https://kopana.atlassian.net/wiki/display/KS/Testing

### resources:
1. resources/validate.xml - Kount xml, used for request's validation
1. resources/correct_salt_cryp.py - sha-256 of the correct salt, used for validation


