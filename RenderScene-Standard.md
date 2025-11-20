## Scene
| Attribute | Type | Comment |
| ------------- |-------------| -------------|
| scene_name | String| Maybe limit to 256 chars? |
| objects| [render_object]|  |
|lights|[light]||
|camera | camera ||
| background_color | color | |

## render_object
| Attribute | Type | Comment |
| ------------- |-------------| -------------|
| name | String| |
| path| String|  |
|scale|Vec3d| y,z, optional|
|translation| Vec3d||
| rotation| Vec3d| Euler Angles |

## light
| Attribute | Type | Comment |
| ------------- |-------------| -------------|
| position| Vec3d||
| luminosity| Number |  = Watt |
|name|String||
|color|color||
| type|String| (ambient, point, directional) |
|rotation | Vec3d | optional: for directional type|
## camera
| Attribute | Type | Comment |
| ------------- |-------------| -------------|
| fov| Number| Range?|
| position| Vec3d  |  |
|paneDistance|Number||
|paneWidth| Number| calculate paneHeigt from Resolution|
| resolution| [Number, Number]| pixel widht, height |
## Color
| Attribute | Type | Comment |
| ------------- |-------------| -------------|
| r| Number|[0.0-1.0]|
| g| Number|[0.0-1.0]  |
|b| Number|[0.0-1.0]|
|a| Number|[0.0-1.0] (optional?)|
## Vec3d
| Attribute | Type | Comment |
| ------------- |-------------| -------------|
| x| Number||
| y| Number||
|z| Number||