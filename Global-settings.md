Most of the settings in ``settings.py`` and ``local_settings.py`` are Django settings and are documented on [the Django site](https://docs.djangoproject.com/en/1.8/ref/settings/).

## Alexia specific settings
### RADIUS_DICT
Default: <tt>'<i>installation directory</i>/utils/auth/radius.dict'</tt>

The location of the RADIUS dictionary translations file.

### RADIUS_HOST 
Default: ``'radius1.utsp.utwente.nl'``

The hostname or IP address of the RADIUS host.

### RADIUS_IDENTIFIER
Default: ``''`` (empty string)

The RADIUS identifier for RADIUS requests.

### RADIUS_PORT
Default: ``1645``

The port of the RADIUS server to connect to.

### RADIUS_SECRET
Default: ``''`` (empty string)

The secret used for RADIUS requests.

