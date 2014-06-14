# v0.1 "Dawn" (current)

  * `IASH_APP_NAME` (string, defaults to `"iash"`): The name of the application.
  * `IASH_APP_NAME_IN_PROMPT` (boolean, defaults to `true`): Whether or not to display the application name in command prompts.
  * `IASH_SYNC_ENV` (boolean, defaults to `true`): This determines whether iash will sync its internal variables with their corresponding environment variables. This is false while iash is running the debug console.

# v0.2 "Firmament" (upcoming)
 _This is about an expected release in the future. Current production versions of iash may not contain the functionality listed below._

  * `IASH_APP_NAME` (string, defaults to `"iash"`): The name of the application.
  * `IASH_APP_NAME_IN_PROMPT` (boolean, defaults to `true`): Whether or not to display the application name in command prompts.
  * `IASH_SYNC_ENV` (boolean, defaults to `true`): This determines whether iash will sync its internal variables with their corresponding environment variables. This is false while iash is running the debug console.
  * `IASH_DEBUG_ACTIVE` (boolean, defaults to `false`): This tells if the iash debug console is running.
    * **WARNING**: This should only be read from. Setting this variable manually can have unforeseen consequences.
  * `IASH_CONFIG_PATH` (string, see defaults below): The path to write configuration files to.
    * **WARNING**: Because iash uses this path to load the previous environment, only the configuration written to the default path will be read.
    * Defaults:
      * Unix-based platforms: `$HOME/.config/$IASH_APP_NAME`
      * Windows Vista+: `%LOCALAPPDATA%/$IASH_APP_NAME`
      * Windows 2000/XP: `%APPDATA%/$IASH_APP_NAME`
