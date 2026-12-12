# VedAstro Ephemeris · Planet & Star Positions

Get longitude, latitude, distance, and velocity for planets, fixed stars, lunar points, and available asteroids. Each example uses an official VedAstro SDK and runs on the public API free tier.

[Open the API builder](https://vedastro.org/Swiss-Ephemeris-Planetary-Positions-Fixed-Stars-Free-API-Builder.html) · [Python index](https://github.com/VedAstro/VedAstro.Ephemeris.Python) · [Node.js index](https://github.com/VedAstro/VedAstro.Ephemeris.NodeJS)

## Pick a scenario

| Scenario | What it answers | What to read |
| --- | --- | --- |
| `mars-on-two-dates` | Where was Mars at the start of January 2000? | Use longitude to place Mars along the ecliptic and speed to see how it was moving. Compare with the second date. |
| `mars-next-week` | Where was Mars one week later? | Compare the longitude with the first date. A crossing at 360 degrees wraps back to zero. |
| `plot-mars` | Where do I plot Mars on an equatorial star chart? | Read the right ascension and declination in degrees from the position row. |

For the first scenario, the SDK calls `EphemerisPositions` with the following parameters. Edit [scenarios.json](scenarios.json) to try your own inputs. Times with a trailing `Z` are in UTC.

```json
{
  "time": "2000-01-01T12:00:00Z",
  "objects": [
    "Mars"
  ]
}
```

## Run it with an SDK

Run the commands from this repository. Replace `mars-on-two-dates` with any scenario name from the table. The scripts print the relevant fields from the response.

### Python

Use Python 3.10 or later. Activate a virtual environment before installing.

```sh
python -m pip install -r requirements.txt
python run.py mars-on-two-dates
```

### Node.js

Use Node.js 22 or later.

```sh
npm ci
node run.cjs mars-on-two-dates
```

### Java

Use JDK 21 and Git. Set `JAVA_HOME` to your JDK. On Windows, enter `.sdk-java`, run `.\mvnw.cmd -DskipTests package`, then return to the example directory for the `java` command.

```sh
git clone https://github.com/VedAstro/VedAstro.Java.git .sdk-java
git -C .sdk-java checkout --detach ecc37ecdf4f4ecfe9f05a39e83f929fea062ca5d
(cd .sdk-java && ./mvnw -DskipTests package)
java --class-path .sdk-java/target/vedastro-1.0.0.jar Run.java mars-on-two-dates
```

### Go

Use Go 1.26 or later.

```sh
go mod download
go run . mars-on-two-dates
```

### Dart

Use Dart 3 and Git.

```sh
dart pub get
dart run run.dart mars-on-two-dates
```

### PHP

Use PHP 8.1 or later with the OpenSSL extension enabled and Git.

```sh
git clone https://github.com/VedAstro/VedAstro.PHP.git .sdk-php
git -C .sdk-php checkout --detach 03a0ae047fdf0038aae6c9b1385970cabccc7ee1
php run.php mars-on-two-dates
```

When running many scenarios on the free tier, pause if the API reports HTTP 429.
