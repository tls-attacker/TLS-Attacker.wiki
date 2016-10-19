For execution of specific tests (fuzzing or test suite) you need to rely on the resources provided with TLS-Attacker. For this purpose, the best way to use TLS-Attacker is to download (or clone) the project source files and compile it with these commands: 
```bash
$ cd TLS-Attacker
$ ./mvnw clean package
```

The resources folder contains keys and and test suite resources needed for deeper investigations. You can also generate a set of your own keys with the provided script (Linux only):
```bash
$ cd resources
$ ./keygen.sh
```