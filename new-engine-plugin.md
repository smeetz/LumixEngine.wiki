 - add project to `projects/genie.lua`
 - add entry point to lib: 
```c++
LUMIX_PLUGIN_ENTRY(<plugin_name>)
{
    return LUMIX_NEW(engine.getAllocator(), <plugin_class>)(engine);
}
```
 - integrate
  * with editor: in `src/editor/world_editor.cpp`, find constructor, add plugin name to `plugins` array
  * with app: in `src/app/main_win.cpp`, find 'void init()' and go to list of `m_engine->getPluginManager().load("..");` stmts, add your own, name must match `<plugin_name>`
 - load via command line
  * make sure dll is in same dir as executable
  * run `studio.exe` with `-plugin` option
