User authentication in Alexia is primarily through [RADIUS](https://en.wikipedia.org/wiki/RADIUS). For fallback also the standard Django authentication can be used.

## RADIUS authentication
To configure RADIUS authentication on the University of Twente, only the [[RADIUS_IDENTIFIER|Global settings#radius_identifier]] and [[RADIUS_SECRET|Global settings#radius_secret]] settings must be set in ``local_settings.py``.

To use another RADIUS server, also the [[RADIUS_HOST|Global settings#radius_host]] and maybe the [[RADIUS_PORT|Global settings#radius_port]] and [[RADIUS_DICT|Global settings#radius_dict]] must be set.

Unknown users will be prompted for their first name, last name and email address after the first login.

## Django authentication
Django authentication is by default enabled.

Passwords must be set using the [[admin panel|Admin panel#users]].