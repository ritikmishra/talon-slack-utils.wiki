## Steps

Begin by adding a method to `ServerTest`, a class found inside `test_cases.py`. The method name should begin with `test_`, and continue with the rest of the feature name. Look at the tests already present for guidance. The only parameter for the method should be `self`.

Continue by adding these lines to the method

    response = self.fetch("/endpoint?text=whattheusersaid")
    self.assertEqual(response.code, 200)


Replace `endpoint` with the correct endpoint to access the feature, and `whattheusersaid` with something the user can be expected to give to the feature. For example, we can expect the user to give `USD` to the BitCoin exchange feature.

If you want, you can add more assertions. Look to other tests inside `test_cases.py` and the source code for `tornado.testing.AsyncHTTPTestCase`. Inside the source code, you will find methods beginning with `assert`. You may use these methods to see if the response is what is expected. 


