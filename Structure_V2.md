this is only the current structure for testing,
in the end it will only be bot.py with a function and resources folder.

## Bot_V2
* /functions  - usual functions for Bot.py
* /resources  - resources for Bot.py
* /ToEmbed    - functions to create embeds based on resources
* Bot.py      - main
* settings.py - contains constants for Bot.py and other functions

## Database_V2
* /_converted1      - direct convertion without fixes and additions
* /export           - output files / compiled databases for the bot
* /Functions
* /ParamFunctions   - convertion of the raw data
* /ParamFunctions_untested - these have to be checked and fixed
* /WIP              - ongoing work param functions
* /resources           - resources

* convertMaster.py   - converts the resources via paramfunctions and saves the result in _converted1
* DownloadFIles.py   - Downloads the latest resources
* MainFunctions.py   - Functions which are used in multiple scripts