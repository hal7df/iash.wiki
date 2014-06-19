```
#include "iash.h"
```

The iash class provides an internal shell in a terminal application.

_Version: 0.2 "Firmament"_

# Functions

## Constructors / Destructors

### Constructor

_Introduced in v0.1 "Dawn"_

```
iash (std::string app_nm="iash",bool appInPrompt=true)
```

The constructor for the iash class.

_Since v0.2 "Firmament"_:It sets all of the internal variables and imports the environment from the last run.

#### Parameters

  * `app_nm`: The name of your application.
  * `appInPrompt`: Whether or not the application name appears in command prompts

## Configuration functions

_Introduced in v0.1 "Dawn"_

### `setAppName()`

```
void setAppName (std::string app_nm)
```

Changes the name of the application.

#### Parameters

  * `app_nm`: The new name of the application.

### `useAppNameInPrompt()`

_Introduced in v0.1 "Dawn"_

```
void useAppNameInPrompt (bool appInPrompt)
```

Sets whether the application name is used in the command prompt.

#### Parameters

  * `appInPrompt`: Whether or not to use the app name in command prompts.

## Commandline functions

### `getCmdLine()`

_Introduced in v0.1 "Dawn"_

```
std::vector<std::string> getCmdLine ()
```

Prompts a command line, parses the input, and returns it as a vector of strings.

#### Return Value

A vector of strings that contains the command line. This includes:

  * The command itself
  * All arguments to the command
  * All options to the command

If this function returns a vector whose first element is `"iash"`, ignore it (i.e. do not call [`cmdNotFound()`](iash-class#cmdnotfound). This command is used to invoke the shell debugger.

### `getLast()`

_Introduced in v0.1 "Dawn"_

```
std::vector<std::string> getLast ()
```

Returns the command line from the last command prompt. This does not prompt a new line.

#### Return value

The vector from the last command prompt.

### `getOptions()`

_Introduced in v0.1. "Dawn"_

```
std::vector<std::string> getOptions ()
```

Returns a vector containing all of the options passed at the last command prompt. This does not prompt a new line.

Single-letter options are denoted by a single `-`, option strings are denoted by `--`.

#### Return value

A vector containing all of the options passed at the last prompt, without the minus characters (for example, `-a` would appear as `a`). Long single-letter option sequences (such as `-abcdef`) are split into individual options (`a`, `b`, `c`, `d`, `e`, `f`).

### `clear()`

_Introduced in v0.1 "Dawn"_

```
void clear ()
```

Clears the command buffer. The [`getLast()`](iash-class#getlast) and [`cmdNotFound()`](iash-class#cmdnotfound) functions will not work after calling this function (until a new command line has been prompted and processed).

## Environment system

iash provides a builtin environment variable system. Every iash shell has various builtin environment variables, for a list of those see [Standard Environment Variables](Standard-Environment-Variables).

### `getEnv_()`

_Introduced in v0.1 "Dawn"_

```
std::string getEnv_string (std::string name)
int getEnv_int (std::string name)
float getEnv_float (std::string name)
bool getEnv_bool (std::string name)
```

Gets an iash environment variable in various forms. The return type is indicated by what follows the underscore.

#### Parameters

  * `name`: The name of the variable.

#### Return value

The environment variable, if it exists. Note that the functions that return types other than `std::string` may not function properly if the variable cannot be translated into that type. The bool function will return false if the variable is something other than "true" is contained in the variable.

### `setEnv()`

_Introduced in v0.1 "Dawn"_

```
void setEnv (std::string name, std::string value)
void setEnv (std::string name, int value)
void setEnv (std::string name, float value)
void setEnv (std::string name, bool value)
```

Sets environment variable `name`, if it exists.

#### Parameters

  * `name`: The name of the environment variable.
  * `value`: The value to set the environment variable to.

### `rmenv()`

_Introduced in v0.1 "Dawn"_

```
void rmenv (std::string name)
```

Removes variable `name` from the environment, provided:

  * it exists
  * it is not a required variable (begins with `IASH_`)

#### Parameters

  * `name`: The name of the environment variable to remove.

### `saveEnv()`

_Introduced in v0.2 "Firmament"_

```
bool saveEnv ()
bool saveEnv (std::string filepath)
```

Saves the environment to file. If no file is specified, the file is `$IASH_CONFIG_PATH/iashenv`.

#### Parameters

  * `filepath`: The file to save the environment to. Note that currently, iash does not support automatic loading from paths other than `$IASH_CONFIG_PATH/iashenv`.

#### Return Value

True if successful, false if not.

### `loadEnv()`

_Introduced in v0.2 "Firmament"_

```
bool loadEnv ()
bool loadEnv (std::string filepath)
```

Loads the environment from file. If no file is specified, the file is `$IASH_CONFIG_PATH/iashenv`.

#### Parameters

  * `filepath`: The file to load from.

#### Return value

True if successful, false if not.

## Miscellaneous functions

### `cmdNotFound()`

_Introduced in v0.1 "Dawn"_

```
void cmdNotFound()
```

Prints a command-not-found message for the command currently in the command buffer.

### `clearScreen()`

_Introduced in v0.1 "Dawn"_

```
void clearScreen()
```

Clears the screen.