# tuic-helper
tuic is a good proxy tool. location: https://github.com/Itsusinn/tuic/releases
This repository helps you to run tuic.  

# download tuic  
Now the version is 1.8.4.
the best is: https://github.com/Itsusinn/tuic
```
wget https://github.com/Itsusinn/tuic/releases/download/v1.8.4/tuic-server-x86_64-linux-musl
wget https://github.com/Itsusinn/tuic/releases/download/v1.8.4/tuic-client-x86_64-linux-musl
wget https://github.com/Itsusinn/tuic/releases/download/v1.8.4/tuic-client-i686-windows.exe

```


# quick tutorial

1. request [zerossl.com](https://zerossl.com/) or [letsencrypt.com](https://letsencrypt.org/) to generate cert and key

If you don't want to request a cert, just generate one, by yourself.  

- method 1 :
```
openssl req -x509 -newkey rsa:4096 -keyout privkey.pem -out fullchain.pem -days 3650 -nodes

```

- method 2: 
In the cert dir, run ssl.sh to gnerate a cert and key.  
```
./ssl.sh  abc.com
```
It will produce serval files:
```bash
abc.com.crt  #certificate
abc.com.key  #private key

rootCA.crt   #ca cert
rootCA.key   #ca key 
```

2.edit the config_server.json
```
{
    "certificate": "./cert/abc.com.crt",
    "private_key": "./cert/abc.com.key",
}

```

3.run tuic-server
```
./tuic-server -c config.json
```

4.run tuic-client
```
# linux
.\tuic-client -c config.json  

# windows
.\tuic-client.exe  -c config.json  
```


# Config file
## uuid generation
UUID v4：

```
550e8400-e29b-41d4-a716-446655440000
├─────────────────────┬───────────────┤
     timestamp            random

format：xxxxxxxx-xxxx-4xxx-yxxx-xxxxxxxxxxxx
           8      4     4     4       12
```
how to generate uuid?
	 
```
# linux
uuidgen
```
access web to get one uuid: https://www.uuidgenerator.net/version4



## server
```
{
    "server": "[::]:443",
    "users": {
        "00000000-0000-0000-0000-000000000000": "passwd"
    },
    "certificate": "./fullchain.pem",
    "private_key": "./privkey.pem",
    "congestion_control": "bbr",
    "alpn": ["h3"],

    "zero_rtt_handshake": false,
    "dual_stack": true,
    "auth_timeout": "3s",
    "task_negotiation_timeout": "3s",
    "max_idle_time": "10s",
    "max_external_packet_size": 1500
}
```


## client 
```
{
	relay: {
		server: 'abc.com:443',
		uuid: "00000000-0000-0000-0000-000000000000",
		password: 'passwd',
		
		// Optional relay settings
		udp_relay_mode: 'native',
		congestion_control: 'bbr',
		zero_rtt_handshake: false,
		disable_sni: true,
		alpn: ['h3'],
		skip_cert_verify: true,		
	},
	
	local: {
		server: '127.0.0.1:1080',
		max_packet_size: 1500,
	},
	
	log_level: 'info',
}
```



# Port forward


```
	local: {
		tcp_forward: [
		  {
			listen: "127.0.0.1:8000",
			remote: "127.0.0.1:8000"
		  }
		]
	},
```

config.json need add acl to allow port forward to localhost.  
see: https://github.com/Itsusinn/tuic/blob/main/tuic-server/tests/config/json5_with_acl_rules.json5
```
 acl: "allow localhost",
```




# Windows GUI 
These terminal in windows will show a black window on the desktop.  
If you want to run the program in the background, please use [gostGUI](https://github.com/woodlyer/gostGUI).  
It's contained In this project.




# Run tuic in the background in Linux
use nohup to run tuic-server in the background.
```
nohup ./tuic-server -c config.json  > logtuic.log  2>&1 &
```


# About tuic
Tuic is based on quic protocol.
Now it only support proxy mode, doesn't support tunnel mode.
It's developed with Rust.  

The speed of tuic is faster than hysteria and kcptun:  
tuic > hysteria > kcptun  



# Reference
config.json from https://github.com/chika0801/tuic-install  
ssl.sh from https://devopscube.com/create-self-signed-certificates-openssl/

















