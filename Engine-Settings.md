# Engine Settings

_This page deal with the configuration of the FabMo Engine. It presents the actual settings that are implemented in the system._

## Presentation

The settings in the Engine are generated automatically by the system at the first launch of it. The settings are controlled by the settings.js file, and will create a app_settings.json file with the default configuration.
you can change the app_settings.json file if you want to change theses settings. The settings.js file will control and approve the app_settings.json file , or throw an error if there is a problem with it.
If a settings is omitted in the app_settings.json file, is value will be the default one.

## Parameters
 - server_port
 - driver
 - debug_lvl
 - install_dir
 - parts_dir
 - db_dir
 - log_dir
 - tmp_dir
