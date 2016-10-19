TLS-Attacker provides currently basic fuzzing capabilities. The best way to use TLS fuzzing is to compile the analyzed code with address sanitizer, for example, OpenSSL as follows:

```bash
cd openssl
./config -fsanitize=address
make -j10
```

This ensures that the server crashes once a boundary violation is detected. See [[TLS Server Compilation|TLS Server Compilation]]

For fuzzing execution you need to download sources and compile TLS-Attacker since you have to rely on some resource files (which are not included in the release version). See [[TLS-Attacker Compilation|TLS-Attacker Compilation]] for more details.

You can then define the properties of the server you are fuzzing. This is done in an XML file:
```xml
<startupCommandsHolder>
    <serverCommand>[link-to-openssl]/apps/openssl </serverCommand>
    <serverPort>51000</serverPort>
    <workflowFolder>resources/fuzzing/workflows</workflowFolder>
    <outputFolder>/tmp/</outputFolder>
    <modifiedVariableTypes>TLS_CONSTANT,LENGTH,COUNT,PUBLIC_KEY,PADDING,SIGNATURE,PLAIN_PROTOCOL_MESSAGE</modifiedVariableTypes>
    <startupCommandsList>
        <startupCommands>
            <fuzzerCommand>simple_fuzzer -connect localhost:$PORT</fuzzerCommand>
            <serverCommandParameters>s_server -quiet -accept $PORT -key resources/rsa1024key.pem -cert resources/rsa1024cert.pem </serverCommandParameters>
            <shortName>openssl-rsa</shortName>
        </startupCommands>
        <startupCommands>
            <fuzzerCommand>simple_fuzzer -connect localhost:$PORT </fuzzerCommand>
            <serverCommandParameters>s_server -quiet -accept $PORT -key resources/ec256key.pem -cert resources/ec256cert.pem </serverCommandParameters>
            <shortName>openssl-ecdhe-ecdsa</shortName>
        </startupCommands>
    </startupCommandsList>
</startupCommandsHolder>
```
If you use this file as an input, TLS-Attacker starts two OpenSSL instances with the given parameters. In this case, one server is configured with RSA and the second with ECDSA.

Set the appropriate reference to your OpenSSL folder, and store the file in `config-multifuzzer-openssl`. Then, you can start TLS-Attacker with a reference to your config file as follows:
```bash
$ cd TLS-Attacker
$ java -jar Runnable/target/TLS-Attacker-1.2.jar -loglevel ERROR multi_fuzzer -startup_command_file config-multifuzzer-openssl
```

TLS-Attacker then starts the TLS servers and then proceeds in two stages. In the first stage, it attempts to execute cryptographic attacks. In the second stage, it attempts to fuzz the server with randomized variable modifications and randomized protocol flows. 

You can see the output of the fuzzing in the folder defined by `outputFolder`. This folder contains invalid TLS flows accepted by the server, or TLS flows causing boundary violations. If you want to re-run a specific TLS flow, you can simply the given workflow file, e.g.:
```bash
$ java -jar Runnable/target/TLS-Attacker-1.2.jar client -workflow_input /tmp/terminated408204.xml
```

Note that the fuzzing implementation is still rather experimental...