# devsdk v2 callbacks

| Callback | Notes |
| -------- | ----- |
|initialize | Called during `devsdk_service_start()` |
|stop | Called during `devsdk_service_stop()` |

# Development in hybrid environment

You can use a custom configuration file. See `processCommandLine()` in `service.c`.