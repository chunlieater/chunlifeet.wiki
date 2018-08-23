* [RequireComponent(typeof(xxx))] xxx 是依赖的组件或者脚本，这样当本脚本运行时会自动挂上xxx脚本。被依赖的脚本在本脚本awake之后awake。
* 脚本加入这个属性后需要先移除该组件再添加一次才能生效。