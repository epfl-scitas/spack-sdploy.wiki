List of changes we want to do before deploying the next stack.

* Add `py-numpy` to packages.yaml
* `R` should have the flag `--with-libtiff` and possibly others. This will prevent from having to add the following ugly line in `modules.yaml`.
```yaml
r:
  environment:
    prepend_path:
      PKG_CONFIG_PATH: 
```
