

Fuzzer:
```bash
- java -jar Fuzzer-1.0-SNAPSHOT-jar-with-dependencies.jar simple_fuzzer -connect localhost:51626 -server_command_file ../resources/command-polarssl -max_fragment_length 4 -heartbeat_mode PEER_ALLOWED_TO_SEND -workflow_trace_type FULL -server_name test.de  -modified_variable_types TLS_CONSTANT,LENGTH,COUNT,PADDING,PUBLIC_KEY,CERTIFICATE -keystore ../resources/keystore-1024.jks -password password -max_transport_response_wait 300 -alias 1024_rsa
```