 - add project to `projects/genie.lua`
 - add entry point to lib: 
```c++
LUMIX_PLUGIN_ENTRY(<plugin_name>)
{
    return LUMIX_NEW(engine.getAllocator(), <plugin_class>)(engine);
}
```
 - integrate with editor
  * `src/editor/world_editor.cpp`: add plugin name to `plugins` array in constructor of `WorldEditorImpl`

 - integrate with app
  * `src/app/main_win.cpp`: add new `m_engine->getPluginManager().load("<plugin_name>");` in `void init()`
 - load via command line
  * make sure dll is in same dir as executable
  * run `studio.exe` with `-plugin` option
