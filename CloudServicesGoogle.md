CloudServicesGoogle.md


#### Using JWT (Service Tokens)

Configure a JWT auth client with your service account email and the pem file that contains your private key. Google Developers Console only provide `.p12` files, but you can convert a `.p12` to `.pem` with the following command:

``` sh
openssl pkcs12 -in key.p12 -nocerts -passin pass:notasecret -nodes -out key.pem
```

Construct a JWT client, and authenticate your requests.

``` js
var jwtClient = new google.auth.JWT(
  'serviceaccount@email.com',
  '/path/to/key.pem',
  null,
  [scope1, scope2],
  'bar@subjectaccount.com');

jwtClient.authorize(function(err, tokens) {
  if (err) {
    console.log(err);
    return;
  }

  // Make an authorized request to list Drive files.
  drive.files.list({ auth: jwtClient }, function(err, resp) {
    // handle err and response
  });
});
```