# Using the Nanoshell Library and coloramasetup in Your Addons

This guide will help you understand how to use the `nanoshell_lib.py` and `coloramasetup.py` libraries in your Nanoshell addons. These libraries provide essential information and utilities that help your addons function better and maintain consistency with the overall user experience.

It is highly recommended that you have read the [Creating add-ons guide](https://github.com/wiktorkono/nanoshell/wiki/Creating-add%E2%80%90ons) before continuing with this guide.

## Table of Contents

-  [Overview](#overview)
-  [Importing the Libraries](#importing-the-libraries)
1. [The Nanoshell Library (`nanoshell_lib.py`)](#1-the-nanoshell-library-nanoshell_libpy)
    - [Available Variables](#available-variables)
    - [Example Usage](#example-usage)
2. [Coloramasetup (`coloramasetup.py`)](#2-coloramasetup-coloramasetuppy)
    - [Available Colors](#available-colors)
    - [Example Usage](#example-usage-1)
3. [Best Practices](#3-best-practices)
-  [Updating and Reloading](#4-updating-and-reloading)

## Overview

- **Nanoshell Library (`bin/nanoshell_lib.py`)**: Stores key information about the Nanoshell environment, such as the current version, system platform, and the number of installed addons and scripts. 
- **Coloramasetup (`bin/coloramasetup.py`)**: Provides color variables, including a customizable accent color, to ensure that addons adhere to the user’s color preferences.

## Importing the Libraries

To use the functionalities provided by the Nanoshell Library and Coloramasetup, you'll need to import them into your addon scripts. Here's how you can do that:

### Importing the Nanoshell Library

To access the Nanoshell Library, simply import the variables you need from `nanoshell_lib.py` like this:

```python
from bin.nanoshell_lib import versionStr, systemPlatform
```

### Importing Coloramasetup

Similarly, to use the color variables from `coloramasetup.py`, import them as follows:

```python
from bin.coloramasetup import a as accentColor, r as resetColor
```

By importing these libraries, you can now use the provided variables and colors in your addon to create a more integrated and user-friendly experience.

> [!TIP]
> It is a good practice to only import the functions or/and variables you need from any of the libraries instead of importing all of them, most of which you won't use anyway.

## 1. The Nanoshell Library (`nanoshell_lib.py`)

The Nanoshell Library is a collection of variables that provide crucial information about the Nanoshell environment. It is located in the `bin/` directory and can be imported into your addons to access this data.

### Available Variables

- `versionStr`: A string representing the current version of Nanoshell.
- `systemPlatform`: The platform on which Nanoshell is running (`win`, `linux`, `darwin`).
- `addonCount`: The total number of addons installed.
- `addonScriptCount`: The total number of addon scripts available.
- `linuxDistroName`: If the system is running Linux, this will be the distro name (e.g. `arch`). Otherwise, it will be `Unavailable`.

### Example Usage

To use the Nanoshell Library in your addon, import the variables you need and utilize them in your functions.

```python
from bin.nanoshell_lib import systemPlatform, versionStr

def addonMain(prompt):
    print(f"Nanoshell Version: {versionStr}")
    print(f"System Platform: {systemPlatform}")

# Example output:
# Nanoshell Version: 0.1.5
# System Platform: linux
```

## 2. Coloramasetup (`coloramasetup.py`)

The `coloramasetup.py` file, also located in the `bin/` directory, provides several color variables that can be used to style text in your addons. This includes a user-configurable accent color, which ensures consistency with the user's preferences.

### Available Colors

- `white`
- `dim`
- `bright`
- `green`
- `light_green`
- `red`
- `r`: Resets the text color to the default terminal color.
- `a`: The user-configurable accent color.

### Example Usage

```python
from bin.coloramasetup import a as accentColor, r as resetColor

def addonMain(prompt):
    print(f"{accentColor}This text will be in the accent color.{resetColor} And this text will be reset to the default color.")
```

## 3. Best Practices

- **Leverage Existing Data**: Instead of re-implementing functionality that the Nanoshell Library already provides, use the existing variables to simplify your code. For instance, use `systemPlatform` from the Nanoshell Library instead of writing your own platform detection code.
- **Color Consistency**: Use the colors from `coloramasetup.py` to ensure that your addon aligns with the user’s color preferences. This will create a consistent and cohesive user experience across all addons.

## Updating and Reloading

Remember that both the Nanoshell Library and Coloramasetup are updated only at startup or when Nanoshell is reloaded using the `reload` command. If a user changes the accent color or installs new addons, they will be prompted to reload Nanoshell to apply these changes.
