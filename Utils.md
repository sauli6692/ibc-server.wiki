* [globals](#globals)
* [logger](#logger)

# Globals
Utilities added to the Feathers application for global access. Check [Services](services#app-decorations) and [Models](models#app-decorations) app decorations for more information.

# Logger
Log utility, uses the [winston library](https://github.com/winstonjs/winston) to configure the logging tool of the application.

Development Configuration
``` javascript
{
  "fileLevel": "debug",
  "consoleLevel": "debug",
  "directory": "logs"
}
```

Example Code

``` javascript
import { logger } from '../../utils/logger';
.
.
.
someFunction() => {
    logger.debug('Debug message');
    logger.info('Information message');
    logger.error('Error message');    
}
```