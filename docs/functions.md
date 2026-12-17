# Functions

Function                 | Description
-------------------------|-----------------------------------
`install_beast2()`       | Install BEAST2
`upgrade_beast2()`       | Upgrade BEAST2, if it is installed
`uninstall_beast2()`     | Uninstall BEAST2
`clear_beastier_cache()` | Clear the `beastier` cache
`clear_beautier_cache()` | Clear the `beautier` cache

## Install BEAST2

```r
beastierinstall::install_beast2()
```

This installs the default version of BEAST2.
Use the `folder_name` argument to install BEAST2 in another folder.

## Upgrade BEAST2

```r
beastierinstall::upgrade_beast2()
```

This stops with an error if BEAST2 is not installed.

## Uninstall BEAST2

```r
beastierinstall::uninstall_beast2()
```
