Per default, debug logging is enabled in all the attacks and TLS client. You can turn off logging by starting TLS-Attacker with:

```bash
java -jar target/TLS-Attacker-1.0.jar -quiet
```

Or you can define specific logging level by:

```bash
java -jar target/TLS-Attacker-1.0.jar -loglevel INFO
```
or 

```bash
java -jar target/TLS-Attacker-1.0.jar -loglevel ERROR
```