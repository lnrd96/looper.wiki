Welcome, contributors! Our plugin utilizes a JUCE's logging mechanism to help debug and trace any issues. This guide will walk you through the process of setting up logging for development purposes.
## Enabling Logging

To enable the logging feature, set the `ENABLE_LOGGING` flag when you configure the project with CMake:
```bash
cmake .. -DENABLE_LOGGING=ON
```
By default, logging is enabled. If you wish to disable it for any reason, you can do:
```bash
cmake .. -DENABLE_LOGGING=OFF
```

Or you may change the standard setting in the root `CMakeLists.txt`.
## Specifying the Log Directory

Our logging setup allows to specify a custom directory for the log files. This can be handy if you want to direct logs to a specific location for analysis.

To specify a log directory, use the LOG_DIRECTORY variable:
```
bash

cmake .. -DLOG_DIRECTORY="/path/to/your/log/directory"
```
If not specified, logs will be placed in the default directory `Plugin/Logfiles`. 

Thank you for contributing, and happy coding!