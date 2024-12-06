1. [Usage](#usage)
1. [Configuration files](#configuration-files)
1. [Sample configuration](#sample-configuration)
1. [Initial setup](#initial-setup)

## Usage
### Command line tool
Command line tool accepts following arguments:
- `--mode modeName` selects the mode in which tool is run (either `online` or `offline`) offline mode means that data is read from local files instead of Ecowitt cloud. Default is `offline`
- `--initial` indicates that this is first run for the specific configuration. If the run is initial the data is fetched for the past 90 days (maximum allowed by Ecowitt) otherwise the default value of last 6 hours is used

Command line tool takes configuration from the `configuration.json` file (see [Configuration files](#configuration-files) for details). The content of configuration file determines where output data is saved. 

Environmental variable `KV_NAME` must be set to the name of Azure Key Vault where [API keys are stored](#initial-setup).

### Azure Function
_TBA_

## Configuration files
The configuration file is a JSON file having following structure:
- `Devices` this is an array of [devices](#device-object) from which data will be collected
- `Output Channels` this is an array of [output channels](#output-channel) to which data will be written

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

#### Output channel configuration
The output channel configuration defines how the device data will be written to the configured [output channels](#output-channel). It has following attributes:
- `ID` - which is unique ID of the output channel to be used for this device
- `CustomChannelsNames` a list of key-values which map device channel names to a friendly / custom names. E.g. instead of using "indoor_ch1" as channel (sensor name), here we can map "indoor_ch1" to "Kitchen" to indicate that this is sensor measuring temperature in the kitchen
- `TimestampFormat` this defines in what format the timestamp for data should be written. It can be either `UTC` which means that the timestamps will be written as UTC strings or `Timestamp` which means that timestamp will be written as Unix timestamps
- `LocationChangesAllowed` this parameter determines whether the change of device location is allowed. If set to `false` and the location of the device has changed from initial location the data will not be written to output channel. The device location is an user configurable setting on Ecowitt devices. Default value is `false`
- `StationTypeChangesAllowed` this indicates if changes of station type are allowed. If set to `false` and the device type has changed from initial one the data will not be written to output channel. The station type consists of hardware type which cannot change and software (firmware) version which can change. Therefore effectively this setting allows to stop saving data to a channel if firmware version changes. Default value is `false`

## Output Channel
Output channel is a storage to which data collected from device is written. The channel has following attributes:
- `Type` indicating the type of channel. Allowed channel types are `File` for disk files and `Blob` for Azure Storage Blobs
- `ID` which is unique ID of this channel
- `URL` which is either a folder path where output files will be stored for `File` channel type or an URL to a container in Azure Storage Account where the blobs will be created.

### File output channel
The file output channel is writing data to a local disk in CSV format. Data files are being created in the folder path defined in the configuration file (URL parameter) and are named using *channelName*_*YYYY* convention where _channelName_ is a name of [device channel](#device-channel) and _YYYY_ is a calendar year of data (data for each year is stored in a separate file). In addition for each channel *channelName*_metadata file is created which keeps the metadata about device channel. 

### Blob output channel
The blob output channel is writing data to a Blob in Azure Storage Account as indicated in the URL set in the configuration file. Each [device channel](#device-channel) is stored in a separate "folder" (denoted by _/channelName_ prefix in blob Name) and blob name is the same as calendar year of data. In addition metadata blob in the same "folder" keeps metadata about device channel.

## Sample Configuration

## Initial setup
In order to use Ecowitt API user must generate his/her own set of API keys as described on [this page](https://doc.ecowitt.net/web/#/apiv3en?page_id=11)
There is an API key and application key in such set. API key is identifying user account and application key identifying specific application (use case). If you already have generated API key it can be reused for this solution, but a separate application key should be created for using this 'ecowittcloud' tool. 

The keys must be placed in Azure Key Vault as secrets named:
- `api-key` for API key
- `application-key` for application key
