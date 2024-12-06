1. [Usage](usage)
1. [Configuration files](configuration-files)
1. [Sample configuration](sample-configuration)

## Usage
### Command line tool
Command line tool accepts following arguments:
- `--mode modeName` selects the mode in which tool is run (either `online` or `offline`) offline mode means that data is read from local files instead of Ecowitt cloud. Default is `offline`
- `--initial` indicates that this is first run for the specific configuration

Command line tool takes configuration from the `configuration.json` file (see [Configuration files](configuration-files) for details)

### Azure Function

## Configuration files
The configuration file is a JSON file having following structure:
- `Devices` this is an array of [devices](device-object) from which data will be collected
- `Output Channels` this is an array of [output channels](output-channel) to which data will be written

### Device object
Device object represents Ecowitt physical devices - these are all-in-one devices with built-in sensors, or gateways which sent data on behalf of independent sensors connected to them. Each device object has following attributes:
- `MAC` is a MAC address of device which is also a unique identifier of physical device
- `PollRateMinutes` is an interval which will be used to poll data from this device. This setting is ignored when running the command line tool
- `ConfiguredChannels` this is an array of device channels (their names/ids) for which data will be polled
- `TemperatureUnit` this is a an indication which unit should be used for this device for temperature data
- `PressureUnit` this is a an indication which unit should be used for this device for pressure data
- `WindSpeedUnit` this is a an indication which unit should be used for this device for wind speed data
- `RainfallUnit` this is a an indication which unit should be used for this device for rainfall data
- `SolarIrradianceUnit` this is a an indication which unit should be used for this device for solar irradiance data
- `OutputChannel` this is the output channel configuration which configures the link between device and an output channel 

#### Device channel
Device channel represents a specific sensor connected to the Ecowitt device. Each channel can provide one or more measurements. For example a temperature sensor can deliver current temperature and dew point temperature. Device can have multiple channels, for example multiple temperature sensors or various types of sensors e.g. wind and rainfall sensor. Each device channel has unique channel name.

#### Measurement units
Ecowitt devices can provide sensor data using multiple units like Celsius and Fahrenheit degrees for temperature or meters per second and miles per hour for wind. The list of configurable units is following (the number in parenthesis denotes the numerical value of the parameter to be used in config file):
- **Temperature** Celsius (1) or Fahrenheit (2)
- **Pressure** hPa (3), inches of Hg (4) or mm of Hg (5)
- **Wind speed** meters per second (6), kilometers per hour (7), knots (8), miles per hour (9), Beaufort scale (10), feets per minute (11)
- **Rainfall** millimeters (12) or inches (13)
- **Solar irradiance** luxes (14), foot candle (15), Watts per square meter (16) 

## Output Channel


## Sample Configuration