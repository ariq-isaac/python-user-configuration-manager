# User Configuration Manager

A Python utility module for managing user application settings and configurations. This module provides a simple interface to add, update, delete, and view user settings stored in a dictionary.

## Features

- **Add Settings**: Add new configuration settings with key-value pairs
- **Update Settings**: Modify existing setting values
- **Delete Settings**: Remove settings from the configuration
- **View Settings**: Display all current settings in a formatted list

## Functions

### `add_setting(settings, new_settings)`
Adds a new setting to the configuration dictionary.

**Parameters:**
- `settings`: Dictionary containing current settings
- `new_settings`: List with [key, value] to add

**Returns:** Success or error message string

**Example:**
```python
add_setting({'theme': 'light'}, ['volume', 'high'])
# Returns: "Setting 'volume' added with value 'high' successfully!"
```

### `update_setting(settings, new_settings)`
Updates the value of an existing setting.

**Parameters:**
- `settings`: Dictionary containing current settings
- `new_settings`: List with [key, value] to update

**Returns:** Success or error message string

**Example:**
```python
update_setting({'theme': 'light'}, ['theme', 'dark'])
# Returns: "Setting 'theme' updated to 'dark' successfully!"
```

### `delete_setting(settings, key)`
Deletes a setting from the configuration.

**Parameters:**
- `settings`: Dictionary containing current settings
- `key`: The setting key to delete

**Returns:** Success or error message string

**Example:**
```python
delete_setting({'theme': 'light', 'volume': 'high'}, 'volume')
# Returns: "Setting 'volume' deleted successfully!"
```

### `view_settings(settings)`
Displays all current settings in a formatted output.

**Parameters:**
- `settings`: Dictionary containing current settings

**Returns:** Formatted string with all settings or "No settings available." if empty

**Example:**
```python
view_settings({'theme': 'dark', 'volume': 'high'})
# Output:
# Current User Settings:
# Theme: dark
# Volume: high
```

## Usage

```python
from UserConfigurationManager import add_setting, update_setting, delete_setting, view_settings

# Create a settings dictionary
my_settings = {'theme': 'light'}

# Add a new setting
print(add_setting(my_settings, ['volume', 'medium']))

# Update a setting
print(update_setting(my_settings, ['theme', 'dark']))

# View all settings
print(view_settings(my_settings))

# Delete a setting
print(delete_setting(my_settings, 'volume'))
```

## Notes

- All keys and values are automatically converted to lowercase for consistency
- Setting keys are capitalized when displayed in `view_settings()`
- Attempting to add a duplicate setting or update/delete a non-existent setting will return an error message
- The module includes test data and a test function call demonstrating the `view_settings()` function
