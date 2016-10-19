TLS-Attacker contains a test framework for creating simple test cases with valid and invalid TLS workflows, in order to validate correct server behaviour. 

For fuzzing execution you need to download sources and compile TLS-Attacker since you have to rely on some resource files (which are not included in the release version). See [[Compilation|Compilation]] for more details.

A sample test suite can be found in the resources folder. You can start it with:
```bash
$ cd TLS-Attacker
$ java -jar Runnable/target/TLS-Attacker-1.2.jar testsuite_server -folder resources/testsuite -connect localhost:4433
```

Currently, two sample test suites are included.
The first test suite checks whether the server correctly handles cipher suites and their support across different protocols. For example, TLS_RSA_WITH_AES_256_CBC_SHA256 should only be supported in TLS 1.2. TLS-Attacker checks whether it can establish a correct handshake with the server. In case of TLS_RSA_WITH_AES_256_CBC_SHA256, only a TLS 1.2 handshake should be successful.

The second test suite validates the correct server behaviour that protects from various cryptographic attacks. As an example, there is a check for the recent padding oracle attack in OpenSSL (CVE-2016-2107). For this purpose, different workflows with invalid padding values are established. An assertion is used to validate whether a correct TLS alert (BAD_RECORD_MAC) is returned:
```xml
<Alert>
   <messageIssuer>SERVER</messageIssuer>
   <level>
       <assertEquals>2</assertEquals>
   </level>
   <description>
       <assertEquals>20</assertEquals>
   </description>
</Alert>
```

While testing Botan 1.11.29, the output looked as follows. There were three tests that failed, because Botan successfully established correct TLS 1.0/1.1 connections while using TLS 1.2 cipher suites:

```bash
13:02:49.236 [main] CONSOLE ServerTestSuite - Summary of successful tests
13:02:49.236 [main] CONSOLE ServerTestSuite -   PaddingOracle
13:02:49.236 [main] CONSOLE ServerTestSuite -   TLS_DHE_DSS_WITH_AES_128_CBC_SHA256
13:02:49.236 [main] CONSOLE ServerTestSuite -   TLS_ECDHE_ECDSA_WITH_AES_128_CBC_SHA256
13:02:49.236 [main] CONSOLE ServerTestSuite -   TLS_DH_RSA_WITH_AES_256_CBC_SHA256
13:02:49.236 [main] CONSOLE ServerTestSuite -   TLS_DH_DSS_WITH_AES_128_CBC_SHA256
13:02:49.236 [main] CONSOLE ServerTestSuite -   TLS_DHE_DSS_WITH_AES_256_CBC_SHA256
13:02:49.236 [main] CONSOLE ServerTestSuite -   TLS_DH_DSS_WITH_AES_256_CBC_SHA256
13:02:49.236 [main] CONSOLE ServerTestSuite -   TLS_ECDHE_RSA_WITH_AES_256_CBC_SHA384
13:02:49.236 [main] CONSOLE ServerTestSuite -   TLS_ECDHE_RSA_WITH_AES_128_CBC_SHA256
13:02:49.236 [main] CONSOLE ServerTestSuite -   TLS_DH_RSA_WITH_AES_128_CBC_SHA256
13:02:49.236 [main] CONSOLE ServerTestSuite -   TLS_ECDHE_ECDSA_WITH_AES_256_CBC_SHA384
13:02:49.236 [main] CONSOLE ServerTestSuite - Summary of failed tests
13:02:49.236 [main] CONSOLE ServerTestSuite -   TLS_RSA_WITH_AES_256_CBC_SHA256
13:02:49.236 [main] CONSOLE ServerTestSuite -   TLS_DHE_RSA_WITH_AES_256_CBC_SHA256
13:02:49.237 [main] CONSOLE ServerTestSuite -   TLS_DHE_RSA_WITH_AES_128_CBC_SHA256
13:02:49.237 [main] CONSOLE ServerTestSuite -   TLS_RSA_WITH_AES_128_CBC_SHA256
13:02:49.237 [main] CONSOLE ServerTestSuite - Successful tests: 11
13:02:49.237 [main] CONSOLE ServerTestSuite - Failed tests: 4
```

Feel free to create new test cases, extend the test suite, and create pull requests.