## Bot
* /model - embed creation
* /res   - resources
* Bot.py - actual bot

## Database
* /Assembly_SRPG - assembly code of the game
* /out           - output files / compiled databases for the bot
* /res           - resources
* /To_Translate  - items which miss a global translation
* converRawData.py - functions to convert data like the game does
* DownloadFiles.py - Downloads the latest resources and saves them in res
* FetchAllEnums.py - fetchs all ENUM types from the assembly code
* GetAllTags.py  - collects all tags from the masterparam (have to be translated)
* GetMissingTranslations.py - collects all untranslated items and saved them in To_Translate

* MainFunctions.py - contains functions which are needed in most DB scripts
* Drops.py         - creates DB for the command farm
* Gear.py          - created DB for the command gear
* Jobs.py          - creates DB for the command job
* Units.py         - created DB for the command unit