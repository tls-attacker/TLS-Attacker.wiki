TLS-Attacker furthermore allows you to apply TLS fuzzing. The best way to use TLS fuzzing is to compile the analyzed code with address sanitizer, for example OpenSSL as follows:

```bash
cd openssl
./config -fsanitize=address
make -j10
```

This ensures that the server crashes once a boundary violation is detected. You can then define the properties of the server you are fuzzing. This is done in an XML file:
```xml
<startupCommandsHolder>
    <serverCommand>../../../servers/openssl-1.1.0-pre1/apps/openssl </serverCommand>
    <serverPort>51000</serverPort>
    <workflowFolder>../resources/fuzzing/workflows</workflowFolder>
    <modifiedVariableTypes>TLS_CONSTANT,LENGTH,COUNT,PUBLIC_KEY,PADDING,SIGNATURE,PLAIN_PROTOCOL_MESSAGE</modifiedVariableTypes>
    <startupCommandsList>
        <startupCommands>
            <fuzzerCommand>simple_fuzzer -connect localhost:$PORT</fuzzerCommand>
            <serverCommandParameters>s_server -quiet -accept $PORT -key ../resources/rsa1024key.pem -cert ../resources/rsa1024cert.pem </serverCommandParameters>
            <shortName>openssl-rsa</shortName>
        </startupCommands>
        <startupCommands>
            <fuzzerCommand>simple_fuzzer -connect localhost:$PORT </fuzzerCommand>
            <serverCommandParameters>s_server -quiet -accept $PORT -key ../resources/ec256key.pem -cert ../resources/ec256cert.pem </serverCommandParameters>
            <shortName>openssl-ecdhe-ecdsa</shortName>
        </startupCommands>
    </startupCommandsList>
</startupCommandsHolder>
```
If you use this file as an input, TLS-Attacker starts two OpenSSL instances with the given parameters. In this case, one server is configured with RSA and the second with ECDSA.

Then, you can start TLS-Attacker from the runnable folder and reference your config file.
```bash
java -jar target/TLS-Attacker-1.0.jar -loglevel ERROR multi_fuzzer -startup_commd_file ../resources/fuzzing/config-multifuzzer-openssl
```

TLS-Attacker then starts the TLS servers and then proceeds in two stages. In the first stage, it executes cryptographic attacks. In the second stage, it attempts to fuzz the server with randomized variable modifications. 