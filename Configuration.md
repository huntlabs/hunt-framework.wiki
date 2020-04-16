# Get config item value
## 1. General framework configuration file
> config/application.conf
```conf
# Upload
upload.path = attachments/
upload.maxSize = 4096000
```

```D
import hunt.framework.Simplify;

long uploadMaxSize = config().upload.maxSize;
```
> More item value reference file [ApplicationConfig.d](https://github.com/huntlabs/hunt-framework/blob/master/source/hunt/framework/config/ApplicationConfig.d#L41)

***

## 2. Custom configuration file
### step1: configuration file
> The custom _test.conf_ file is in the _config/_ directory
```
setting.welcome= hello
```
### step2: configuration mapping
> The custom _TestConfig.d_ file is in the _source/app/config/_ directory
```D
module app.config.TestConfig;

import hunt.util.Configuration;

@ConfigurationFile("test") // Consistent with conf file name
class TestConfig
{
    SettingConfig setting;
}

struct SettingConfig
{
    string welcome;
}
```
### step3 : how to use

```D
import hunt.framework.Simplify;
import app.config.TestConfig;

auto testConfig = configManager().load!TestConfig();
string welcome = testConfig.setting.welcome;
```