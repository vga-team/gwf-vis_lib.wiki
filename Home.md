The GWF-Vis library provides a set of APIs to create an interactive visual analytics dashboard to visualize geospatial data such as the ones produced by hydrological models. GWF-Vis is built on top of the library [VGA](https://github.com/vga-team/python-helper/wiki). GWF-Vis can be installed through a terminal or Jupyter Notebook. A visualization platform built on top of the GWF-Vis is hosted at [GWF-Vis Platform](https://gwf-vis.usask.ca/v2/).

GWF-Vis library provides a set of plugins. The details of these plugins are available here: [GWF Vis plugins](https://github.com/vga-team/gwf-vis-default-plugins/wiki).

# Examples
See [here](https://github.com/vga-team/gwf-vis-python-examples) for the codes that generated the following outputs.

- A set of pins on a map: https://give a short link for U15.py output) 
- Choropleth map for GDP: 
- Visualization for a SUMMA output:
- Visualization for a MESH output:
- add for the others //TO DO

# Installation
In terminal
```sh
pip install git+https://github.com/vga-team/gwf-vis-python-helper.git
```
Or in Jupyter Notebook
```
! pip install git+https://github.com/vga-team/gwf-vis-python-helper.git
```

# Getting started
## Initialize a GWF Vis configuration
* Import the modules:
  ```py
  import vga
  from gwfvis import conf as gwfvisconf
  ```
* Create a `vis_config` object and set its view properties
  ```py
  vis_config = gwfvisconf.create_config()
  vga.set_view(vis_config, center=[0, 0], zoom=2)
  ```

## Load `gwfvisdb` data provider
It is optional, but many GWF-Vis-specific plugins require it. It helps to select the data to be visualized.
```py
data_provider_plugin = vga.add_plugin(vis_config, name=gwfvisconf.PluginNames.SQLITE_LOCAL_DATA_PROVIDER)
data_provider_plugin = vga.add_plugin(vis_config, name=gwfvisconf.PluginNames.GWFVISDB_DATA_PROVIDER)
```

## Add GeoJSON layer
```py
data_source = 'gwfvisdb:https://my.domian/my-data.gwfvisdb'
geojson_layer = vga.add_plugin(
    config=vis_config, name=gwfvisconf.PluginNames.GEOJSON_LAYER)
vga.set_plugin_props(
    gdp_layer,
    {
        'displayName': 'My Data',
        'layerType': 'overlay',
        'active': True
    }
)
```

## Add data control
```py
data_control = vga.add_plugin(
    config=vis_config, name=gwfvisconf.PluginNames.DATA_CONTROL, container='main', props={
        'dataSources': [data_source],
        'dataSourceDict': {'My Data': data_source}
    }
)
```
Here the `dataSourceDict` declares display names and the data source strings.

## Add metadata
```py
metadata = vga.add_plugin(config=vis_config, name=gwfvisconf.PluginNames.METADATA, container='sidebar', container_props={'slot': 'top'})
```
Here the `container='sidebar'` and `container_props={'slot': 'top'})` make it stick to the top of the sidebar.

## Add line chart
```py
metadata = vga.add_plugin(
    config=vis_config, name=gwfvisconf.PluginNames.LINE_CHART, container='sidebar', props={
        'dataFor': {
            'variableName': 'MyVariable',
            'dimensionName': 'time',
            'dataSource': data_source,
        },
        'locationLabelKey': 'NAME',
    })

```
Here the `locationLabelKey` specifies that the line chart corresponding to a location should get the label from the location's metadata.




# Usage Details

## Import
```py
from gwfvis import conf, db
```
Here `conf` contains helpers for making a gwfvis configuration and `db` contains helpers for operating a gwfvisdb.

## `conf` module
```py
from gwfvis import conf
```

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
Many of the GWF-Vis specific VGA plugins require the `gwfvisdb` data provider. The following code shows how to load the `gwfvisdb` data provider.
```py
vis_config = conf.create_config()

data_provider_plugin = vga.add_plugin(vis_config, name=gwfvisconf.PluginNames.SQLITE_LOCAL_DATA_PROVIDER)
data_provider_plugin = vga.add_plugin(vis_config, name=gwfvisconf.PluginNames.GWFVISDB_DATA_PROVIDER)
```

## `db` module
```py
from gwfvis import db
```

### Read a `gwfvisdb`
`db.read_gwfvis_db()` function, which takes a single `path` parameter and returns a `Options` object, provides a way to read the `gwfvisdb` file.  
Assuming a `gwfvisdb` file is located at `./my-data.gwfvisdb`, it can be read by using the following code:
```py
options = db.read_gwfvis_db("./my-data.gwfvisdb")
```
For the detailed data structure of the `Options` object, see [here](https://github.com/vga-team/gwf-vis-python-helper/blob/main/gwfvis/db/__init__.py). 

### Generate a `gwfvisdb`
No matter the format of the original data, if the data can be converted into the `Options` data structure (see [here](https://github.com/vga-team/gwf-vis-python-helper/blob/main/gwfvis/db/__init__.py)), `db.generate_gwfvis_db()` function can be used to make a `gwfvisdb` file. It takes two parameters: `path` and `options`.  
The following code shows how to generate a `gwfvisdb` file to `./my-data.gwfvisdb` with a processed `Options` object:
```py
options = some_sort_of_processing_with_the_original_data()
db.generate_gwfvis_db("./my-data.gwfvisdb", options)
```
