The GWF Vis python helper library provides a Python interface to create GWF Vis specific VGA visualization. It should use with the [VGA Python Helper](https://github.com/vga-team/python-helper/wiki) and [default GWF Vis plugins](https://github.com/vga-team/gwf-vis-default-plugins/wiki). 

# Installation
In terminal
```sh
pip install git+https://github.com/vga-team/gwf-vis-python-helper.git
```
Or in Jupyter Notebook
```
! pip install git+https://github.com/vga-team/gwf-vis-python-helper.git
```

# Import
```py
from gwfvis import conf, db
```
Where `conf` contains helpers for making a gwfvis conf and `db` contains helpers for operating a gwfvisdb.

# Usage
## `conf` module
### Create a new config
```py
my_config = conf.create_config()
```
Instead of creating an empty config as `vga.create_config()` does, it creates a recommended starter conf for GWF Vis, which includes a default map base layer and a set of [default GWF Vis plugins](https://github.com/vga-team/gwf-vis-default-plugins/wiki) imported.

### Use pre-defined constants
#### Plugin names 
If the recommended starter config is used, the imported plugin names can be obtained by `conf.PluginNames`. For example, the below code snippet is used to create a GeoJSON Layer plugin.
```py
vis_config = conf.create_config()
vga.add_plugin(config=vis_config, name=conf.PluginNames.GEOJSON_LAYER)
```

### Use GWF Vis data provider
For many of the GWF Vis specified VGA plugins, they require to have `gwfvisdb` data provider loaded. The following code shows how to load the `gwfvisdb` data provider.
```py
vis_config = conf.create_config()

data_provider_plugin = vga.add_plugin(vis_config, name=gwfvisconf.PluginNames.SQLITE_LOCAL_DATA_PROVIDER)
data_provider_plugin = vga.add_plugin(vis_config, name=gwfvisconf.PluginNames.GWFVISDB_DATA_PROVIDER)
```

## `db` module
### Read a gwfvisdb file
To be finished...