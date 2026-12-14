# 🪐 Planet & Star Positions · VedAstro Ephemeris

![Line plot of Mars's ecliptic longitude on January 1 and January 8, 2000](./docs/example.png)

Build a sky chart or track a planet over time. Get ecliptic and equatorial positions, distances, and speeds.

**[Try the API builder ↗](https://vedastro.org/Swiss-Ephemeris-Planetary-Positions-Fixed-Stars-Free-API-Builder.html)** · [Pick a scenario](#-pick-a-scenario) · [Run an example](#-run-an-example) · [Read a result](#-read-a-result)

## Where is a planet, and which way is it moving?

A planet’s ecliptic longitude locates it along the zodiac, while latitude measures its angle above or below the ecliptic. A position alone gives a point on a chart. Adding speed tells a charting app which way the point is moving at that instant. [Swiss Ephemeris position and speed components](https://www.astro.com/swisseph/swephprg.htm#position-and-speed-double-xx6).

### Drawing a track across the sky

Request the same body on successive dates with the same origin and coordinate frame. Plot the positions in time order. In geocentric ecliptic coordinates, a negative longitude speed identifies retrograde motion. Near 0°, unwrap the longitude before drawing a line so the track crosses the boundary smoothly.

For a production integration, see [API pricing and key purchase options](https://vedastro.org/Developer-API-Pricing.html).

## 🚀 Run an example

Clone this repo, then run either set of commands from its root. The examples use the official SDKs and work on the public free tier. Pick any scenario name from the list below.

**Python 3.10+** · Activate a virtual environment before installing.

```sh
python -m pip install -r requirements.txt
python run.py mars-on-two-dates
```

**Node.js 22+**

```sh
npm ci
node run.cjs mars-on-two-dates
```

The same scenarios also run in [Java, Go, Dart, and PHP](#-more-sdks).

## 🎯 Pick a scenario

1. **Where was Mars at the start of January 2000?**
   Run `mars-on-two-dates`. Use longitude to place Mars along the ecliptic and speed to see how it was moving. Compare with the second date.

2. **Where was Mars one week later?**
   Run `mars-next-week`. Compare the longitude with the first date. A crossing at 360 degrees wraps back to zero.

3. **Where do I plot Mars on an equatorial star chart?**
   Run `plot-mars`. Read the right ascension and declination in degrees from the position row.

4. **Where were the Sun, Moon, and Venus at the same instant?**
   Run `planet-lineup`. Use each row's longitude to place the three markers on one chart.

5. **How far was Mars from Earth one month later?**
   Run `mars-distance`. Read distanceAu for the Earth-to-Mars distance in astronomical units.

Edit the inputs and output fields in [scenarios.json](./scenarios.json) to make a scenario your own. A trailing `Z` in a timestamp means UTC.

## 📊 Read a result

**Where was Mars at the start of January 2000?**

Use longitude to place Mars along the ecliptic and speed to see how it was moving. Compare with the second date. Here is a shortened result from the live API. Decimals are rounded for readability.

```json
{
  "timeUtc": "2000-01-01T12:00:00.0000000Z",
  "frame": "Ecliptic",
  "positions": [
    {
      "object": "Mars",
      "distanceAu": 1.84968746,
      "longitudeDegrees": 327.96331651,
      "latitudeDegrees": -1.0677829,
      "longitudeDegreesPerDay": 0.77567277
    }
  ]
}
```

<details>
<summary>See the inputs for this request</summary>

The SDK calls `EphemerisPositions` with these inputs.

```json
{
  "time": "2000-01-01T12:00:00Z",
  "objects": [
    "Mars"
  ]
}
```

</details>

## 🧰 More SDKs

<details>
<summary>Java</summary>

Use JDK 21 and Git. Set `JAVA_HOME` to your JDK. On Windows, enter `.sdk-java`, run `.\mvnw.cmd -DskipTests package`, then return to the example directory for the `java` command.

```sh
git clone https://github.com/VedAstro/VedAstro.Java.git .sdk-java
git -C .sdk-java checkout --detach ecc37ecdf4f4ecfe9f05a39e83f929fea062ca5d
(cd .sdk-java && ./mvnw -DskipTests package)
java --class-path .sdk-java/target/vedastro-1.0.0.jar Run.java mars-on-two-dates
```

</details>

<details>
<summary>Go</summary>

Use Go 1.26 or later.

```sh
go mod download
go run . mars-on-two-dates
```

</details>

<details>
<summary>Dart</summary>

Use Dart 3 and Git.

```sh
dart pub get
dart run run.dart mars-on-two-dates
```

</details>

<details>
<summary>PHP</summary>

Use PHP 8.1 or later with the OpenSSL extension enabled and Git.

```sh
git clone https://github.com/VedAstro/VedAstro.PHP.git .sdk-php
git -C .sdk-php checkout --detach 03a0ae047fdf0038aae6c9b1385970cabccc7ee1
php run.php mars-on-two-dates
```

</details>

If you hit the free-tier limit while trying several examples, wait a minute and run the next one.

[Browse all Ephemeris repos from the Python index](https://github.com/VedAstro/VedAstro.Ephemeris.Python) · [Node.js index](https://github.com/VedAstro/VedAstro.Ephemeris.NodeJS) · [MIT license](./LICENSE)
