Per default, debug logging is enabled in all the attacks and TLS client. You can turn off logging by starting the TLS-Attacker client with the following parameter:

```bash
java -jar target/TLS-Attacker-1.0.jar -quiet client ...
```

Or you can use specific log4j logging level by:

```bash
java -jar target/TLS-Attacker-1.0.jar -loglevel INFO client ...
```
or 

```bash
java -jar target/TLS-Attacker-1.0.jar -loglevel ERROR client
```

This also applies to starting the implemented TLS attacks.