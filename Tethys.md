## Getting Started

#### Install
```
$ curl https://raw.githubusercontent.com/tethysplatform/tethys/release/scripts/install_tethys.sh -o ./install_tethys.sh
$ bash install_tethys.sh -b release
```

#### Configure
`. ~/.bash_profile`

#### Start server
```
$ t
$ tms		// this starts the server http://127.0.0.1:8000
```

#### Access client
http://127.0.0.1:8000

#### Login
- User: admin
- Password: pass

```
$ t
$ tstart
```

## Important Paths

#### Home directory
```
~/.tethys/
    miniconda.sh		
    portal_config.yml
    psql			
    tethys
```

#### Log
`.tethys/tethys-dev/psql/logfile`

## Troubleshooting
I have another instance of PostgreSQL running on my machine ($ brew services) listening to port 5432 for Metalnx.

I needed to update the /Users/me/.tethys/tethys-dev/psql/data/:
```
#------------------------------------------------------------------------------
# CONNECTIONS AND AUTHENTICATION
#------------------------------------------------------------------------------

# - Connection Settings -

#listen_addresses = 'localhost'		# what IP address(es) to listen on;
					# comma-separated list of addresses;
					# defaults to 'localhost'; use '*' for all
					# (change requires restart)
port = 5436				# (change requires restart)
``
Then I needed to restart my Tethys database:
`pg_ctl -D '/Users/me/.tethys/tethys-dev/psql/data' -l logfile restart`

## Resources
- https://github.com/tethysplatform/tethys
- http://www.tethysplatform.org/
