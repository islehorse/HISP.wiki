by default HISPd will look for its config file and game assets within the working directory;
however this can be changed using the following command line arguments;

```
--config-file
--log-to-file
--config-directory
--assets-directory
```

these can alternatively be changed via environment variables;
```
HISP_ASSETS_DIR
HISP_CONFIG_DIR
HISP_LOG_FILE
HISP_CONFIG_FILE
```

the assets directory is where the Horse Isle Map Data (HI1.MAP) and the GameData JSON files is stored, 
the config directory is where the server.properties file and the Cross Domain Policy files are stored,

by default both of these are the working directory.

if you are using Docker setup; or installed HISP from a .deb or as a systemd service; then your config directory is;
``/etc/hisp``


