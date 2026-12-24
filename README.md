# SOAP tests in CI

A small working example that runs a SOAP test suite on every pull request with [SoapDeck](https://soapdeck.dev).

The pipeline installs SoapDeck, starts a mock service, runs the suite and saves a JUnit report. Pick the file for your CI service:

- GitHub Actions: `.github/workflows/soap-tests.yml`
- GitLab CI: `.gitlab-ci.yml`
- Azure Pipelines: `azure-pipelines.yml`

`orders-soapdeck/` is the SoapDeck project: one WSDL, one request, a mock service, and a suite that checks a known order and an unknown one.

## Run it on your computer

Install [SoapDeck](https://soapdeck.dev/download), then start the mock in one terminal:

```sh
soapdeck mock -project ./orders-soapdeck
```

Run the tests in another:

```sh
soapdeck test -project ./orders-soapdeck -suite Smoke -junit report.xml
```

To see a failure, change `//status = SHIPPED` to `//status = DELIVERED` in `orders-soapdeck/soapdeck.json` and run it again.

## Use your own service

Replace `orders-soapdeck` with your project folder, remove the mock lines and set `HOST` in the pipeline. For HTTP Basic authentication, save the Base64 of `username:password` as a secret named `SOAP_BASIC_AUTH`. Azure Pipelines also needs an `env` mapping, shown in its guide. The mock doesn't check credentials.
