# Structure

## Format

The file format is called `rscn` (Render Scene). It is a renamed .zip-archive that contains a file `scene.json`.
Optionally, the archive may also contain obj files, or directories that contain obj files .

# Scene Model

`scene.json` stores all information for the scene.

## Scene

| Attribute | Type | Comment |
| ------------- |-------------| -------------|
| scene_name | String| Maybe limit to 256 chars? |
| objects| [render_object]| |
|lights|[light]||
|camera | camera ||
| background_color | color | |

## render_object

| Attribute | Type | Comment |
| ------------- |-------------| -------------|
| name | String| |
| path| String| |
|scale|Vec3d| y,z, optional|
|translation| Vec3d||
| rotation| Vec3d| Euler Angles |

## light

| Attribute | Type | Comment |
| ------------- |-------------| -------------|
| position| Vec3d||
| luminosity| Number | = Watt |
|name|String||
|color|color||
| type|String| (ambient, point, directional) |
|rotation | Vec3d | optional: for directional type|

## camera

| Attribute | Type | Comment |
| ------------- |-------------| -------------|
|position| Vec3d | |
| look_at | Vec3d ||
| up | Vec3d ||
|pane_distance|Number||
|pane_width| Number| calculate paneHeigt from Resolution|
|resolution| [Number, Number]| pixel widht, height |

## Color

| Attribute | Type | Comment |
| ------------- |-------------| -------------|
|r| Number|[0.0-1.0]|
|g| Number|[0.0-1.0] |
|b| Number|[0.0-1.0]|
|a| Number|[0.0-1.0] (optional?)|

## Vec3d

| Attribute | Type | Comment |
| ------------- |-------------| -------------|
| x| Number||
| y| Number||
|z| Number||

## Example json file

```json
{
    "scene_name": "example",
    "objects": [
        {
            "name": "cube",
            "path": "obj/cube_bare.obj",
            "scale": {
                "x": 1.0,
                "y": 1.0,
                "z": 1.0
            },
            "rotation": {
                "x": 0.0,
                "y": 0.0,
                "z": 0.0
            },
            "translation": {
                "x": 0.0,
                "y": 0.0,
                "z": 0.0
            }
        }
    ],
    "background_color": {
        "r": 0.0,
        "g": 0.0,
        "b": 0.0
    },
    "camera": {
        "position": {
            "x": 7.5,
            "y": -7.0,
            "z": 5.0
        },
        "look_at": {
            "x": 64.0,
            "y": 0.0,
            "z": 46.0
        },
        "up": {
            "x": 5.0,
            "y": -10.0,
            "z": 0.0
        },
        "pane_distance": 50.0,
        "pane_width": 100.0,
        "resolution": {
            "x": 1920,
            "y": 1080
        }
    },
    "lights": [
        {
            "name": "light 1",
            "type": "point",
            "luminosity": 1000.0,
            "position": {
                "x": -2.0,
                "y": -7.0,
                "z": 6.0
            },
            "color": {
                "r": 1.0,
                "g": 1.0,
                "b": 1.0
            }
        },
        {
            "name": "light 2",
            "type": "point",
            "luminosity": 300.0,
            "position": {
                "x": 7.8,
                "y": -3.0,
                "z": 5.0
            },
            "color": {
                "r": 1.0,
                "g": 0.06,
                "b": 0.08
            }
        },
        {
            "name": "light 3",
            "type": "point",
            "luminosity": 100.0,
            "position": {
                "x": 3.0,
                "y": 7.6,
                "z": 8.5
            },
            "color": {
                "r": 0.04,
                "g": 1.0,
                "b": 0.15
            }
        }
    ]
}
```
