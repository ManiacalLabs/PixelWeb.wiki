Python has some great functionality around being able to inspect the contents of a module or package without prior knowledge, but PixelWeb still needs a little help loading previously unseen modules. That help comes in the form of the MANIFEST property.

MANIFEST is just a list Python dictionaries that contains information telling PixelWeb what is available in the module, what the parameters are, and how to load everything. It should always be placed at the very end of a module file, in the global scope. You can build the MANIFEST property by hand, but for animations there is a quicker way. Once PixelWeb is installed, simply run the following at the console:

```bash
pixelweb_genmanifest <module_file_path>
```

This will scan the file for valid animations and automatically append a stub MANIFEST to the end of the module file, if it finds any. Once complete, you will still need to fill in any information that it could not automatically pull from the file.

A basic MANIFEST and it's corresponding animation will look like this:

```python
class MyAnimation(BaseMatrixAnim):
    def __init__(self, led, fill = colors.Red, growth=2, clear = False):
        super(MyAnimation, self).__init__(led)
        #init here

    def step(self, amt = 1):
        #anim code here

MANIFEST = [
        {
            "id":"MyAnimation",
            "class":MyAnimation,
            "type": "animation",
            "display": "My Animation",
            "controller": "matrix",
            "desc": "My First Animation",
            "params": [{
                "id": "fill",
                "label": "Fill Color",
                "type": "color",
                "default": (255,0,0),
                "help":"Color to fill the screen"
            },{
                "id": "growth",
                "label": "Growth",
                "type": "int",
                "default": 2,
                "help":"How fast to fill the screen"
            },{
                "id": "clear",
                "label": "Clear After",
                "type": "bool",
                "default": False,
                "help":"Enable to clear screen when complete"
            },]
        }
]
```

Note that ```pixelweb_genmanifest``` can only infer default value or value data-type if a default parameter is provided in the class definition. If not, you will have to fill that information in manually.

Also note that the root of MANIFEST is a Python list. By adding multiple dictionaries in the list, you can add PixelWeb definitions for any other animation, driver, or controller that lives in the module. ```pixelweb_genmanifest``` will only, however, pick up animations.

The items in each MANIFEST dictionary entry are as follows:

#### id
Unique ID name of the entry, which is used by PixelWeb for tracking. Any string is valid and is not human read at any point. For uniqueness, a format like "anim.<developer_name>.<anim_name>" is recommended.

#### class
The class object that this entry represents.

#### type
Type of object represented by the manifest entry. Valid options are:
```
animation
controller
driver
preset
```

#### display
Display string to show in the PixelWeb UI.

#### controller
For animations only. Specifies the controller type required by the animation. Built in options are:

- strip - LEDStrip
- matrix - LEDMatrix

Custom controllers or controller pre-configs can specify any [control_type](#control_type) value and animations that use that should controller should match that string here.

#### desc
Tool-tip detail information to show in PixelWeb UI.

## params
***
Contains a list of dictionaries, each of which specify a control to be shown in the PixelWeb UI. Each parameter requires *id* and *label* entries, the rest are optional. The available parameter entries are:

#### id
The *exact* parameter name as specified in the Class \_\_init\_\_ method definition.

#### label
Label string to display in the PixelWeb parameter UI

#### type
Type of parameter value represented by the entry. See [Parameter Types](#parameter-types) below for more details.

#### default
Default value used by the parameter.

#### help
Tool-tip pop-up text to display when hovering over the parameter in the PixelWeb UI.


## Parameter Types
***

Below are the valid parameter [type](#type) values and details on any associated entries that can be added to the parameter dictionary to control its use.

#### int
``` python
{
    "id": "number",
    "label": "Integer",
    "type": "int",
    "min": 1,
    "max": 64
    "default": 16,
    "help": "Integer Value",
}
```
Specifies an integer input value. *min* and *max* (inclusive) can also be specified and the PixelWeb UI will constrain the value.

#### float
``` python
{
    "id": "number",
    "label": "Floating",
    "type": "float",
    "min": 1,
    "max": 64
    "default": 16,
    "help": "Float Value",
}
```
Specifies an integer input value. *min* and *max* (inclusive) can also be specified and the PixelWeb UI will constrain the value.

#### bool
``` python
{
    "id": "useColor",
    "label": "Boolean",
    "type": "bool",
    "default": False,
    "help": "True/False Value",
}
```
Specifies a True/False value. Will be displayed as a simple labeled toggle.


#### str
``` python
{
    "id": "device",
    "label": "SPI Device Path",
    "type": "str",
    "default": "/dev/spidev0.0",
}
```
Specifies string value.

#### str_multi
``` python
{
    "id": "image_files",
    "label": "Image Files",
    "type": "str_multi",
    "default": [],
    "help":"Image files to laod",
}
```
Specifies a list of string values. Values can be dynamically added and removed in the PixelWeb UI.

#### color
``` python
{
    "id": "fill",
    "label": "Fill Color",
    "type": "color",
    "default": (255,0,0),
}
```
Specifies a color value which can be selected with a graphical color selector in the PixelWeb UI. Values are represented as a 3-value RGB tuple (pure Red in the above example).

#### combo
``` python
{
    "id": "value",
    "label": "Choose Value",
    "type": "combo",
    "options": {
        0: "RGB",
        1: "RBG",
        2: "GRB"
    },
    "default": 0
}
```
Displays a drop-down control in the PixelWeb UI. The *options* entry is a dictionary specifying what to display in the drop-down. Each key is the data that will be returned when selected and the dictionary value is what will be displayed in the drop-down. If the data value is more complicated than a number or string (such as a list), you can specify an *options_map* like this:

```python
"options": {
    0: "RGB",
    1: "RBG",
    2: "GRB"
},
"options_map": [
    [0, 1, 2],
    [0, 2, 1],
    [1, 0, 2]
],
```

#### multi
```python
{
    "help": "Colors",
    "id": "rain_colors",
    "label": "Colors",
    "type": "multi",
    "controls": {
        "default": (0,255,0),
        "help": "Drop color",
        "label": "Color",
        "type": "color"
    },
    "default": [(0,255,0), (255,0,0)]
}
```

Displays multiple controls of any other type under a single heading. The *controls* entry can be a single dictionary as show above containing a parameter definition, just like any other. In this case you will be able to have one or more controls of that type and dynamically add or remove them in the PixelWeb UI. If the *default* entry is provided, it must be a list of size 1 or greater, with each value being of the type specified by the *controls* definition.

Optionally, you can instead define *controls* as a list  of parameter definitions. In this case with will show *just* those control types and add/remove will not be available, as shown below.

```python
{
    "help": "Image placement offset",
    "id": "offset",
    "label": "Offset",
    "type": "multi",
    "controls": [{
        "label": "X",
        "type": "int",
        "default": 0
    },{
        "label": "Y",
        "type": "int",
        "default": 0
    }],
    "default": [0,0]
}
```

In this case, if the *default* entry is provided it must be a list of exactly the same size as the *controls* list which each value the same as that represented by each control definition, in the same order.

Optionally, *type* can be specified as "multi_tuple". This will force contained values of the [color](#color), [str_multi](#str_multi), and the returned list itself to be converted to a tuple before being passed to the class object.
