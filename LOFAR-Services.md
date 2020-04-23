The two LOFAR services are: [lofar-stage](https://github.com/micro-infrastructure/adaptor-lofar-stage) and [lofar-download](https://github.com/micro-infrastructure/adaptor-lofar-download).

## Deployment
The lofar-download service needs a static port, as HPC jobs will need to perform callbacks:

__PUT__: /api/v1/user
```json
{
  "email": "onno@process-project.eu",
  "namespace": "onno",
  "folders": [],
  "staticPorts": {
    "lofar-download": 32089
  }
}
```

Create a deployment of the services as follows, injecting LOFAR-specific configuration through environment variables: 

__POST__: /api/v1/infrastructure
```json
{
  "name": "lofar-infra",
  "namespace": "onno",
  "dedicatedNode": false,
  "deployNode": "sne-dtn-03.vlan7.uvalight.net",
  "storageAdaptorContainers": [],
  "initContainers": [],
  "logicContainers": [
    {
      "name": "rabbitmq",
      "type": "rabbitmq"
    },
    {
      "name": "lofar-stage",
      "type": "lofar-stage",
      "env": {
        "LOFAR_USERNAME": "...",
        "LOFAR_PASSWORD": "..."
      },
      "service": {
        "enabled": true
      }
    },
    {
      "name": "lofar-download",
      "type": "lofar-download",
      "env": {
        "LOFARDOWNLOAD_SERVICE": "http://lobcder.process-project.eu:32089",
        "LOFAR_CERTIFICATE": "..."
      },
      "service": {
        "enabled": true
      }
    }
  ]
}
```

The `LOFAR_USERNAME` and `LOFAR_PASSWORD` are the credentials for the [LTA](http://lta.lofar.eu). `LOFAR_CERTIFICATE` is a [proxy certificate](https://www.astron.nl/lofarwiki/doku.php?id=public:grid_srm_software_installation#usage) to be used for LTA access. The `LOFARDOWNLOAD_SERVICE` is used by jobs on HPC clusters as callback target, make sure it matches the static port.

## Usage

### Stage
First, stage some files at the LTA. This can be done by specifying SURLs or an observation id. The webhook is optional.

__POST__: /stage (lofar-stage)
```json
{
  "id": "stage",
  "cmd": {
    "src": {
      "paths": [
        "srm://srm.grid.sara.nl:8443/pnfs/grid.sara.nl/data/lofar/ops/projects/lc2_020/250048/L250048_SB311_uv.dppp.MS_b8783fe7.tar",
        "srm://srm.grid.sara.nl:8443/pnfs/grid.sara.nl/data/lofar/ops/projects/lc2_020/250048/L250048_SB312_uv.dppp.MS_eef33b5d.tar",
        "srm://srm.grid.sara.nl:8443/pnfs/grid.sara.nl/data/lofar/ops/projects/lc2_020/250048/L250048_SB313_uv.dppp.MS_7cfeb1b2.tar",
        "srm://srm.grid.sara.nl:8443/pnfs/grid.sara.nl/data/lofar/ops/projects/lc2_020/250048/L250048_SB314_uv.dppp.MS_fc3f8ad6.tar"
      ]
    }
  },
  "webhook": {
    "method": "POST",
    "url": "...",
    "headers": {
      "x-access-token": "..."
    }
  }
}
```
– or –
```json
{
  "id": "stage",
  "cmd": {
    "src": {
      "id": 456100
    },
    "credentials": {
      "lofarUsername": "...",
      "lofarPassword": "..."
    }
  },
  "webhook": {
    "method": "POST",
    "url": "...",
    "headers": {
      "x-access-token": "..."
    }
  }
}
```
The LTA credentials can, optionally, be overriden by providing a `credentials` object (see request above).

The service will monitor the staging, upon completion it will perform (if `webhook` object provided) a callback with payload:
```json
{
    "requestId": 67014,
    "surls": [
        "srm://srm.grid.sara.nl:8443/pnfs/grid.sara.nl/data/lofar/ops/projects/lc2_020/250048/L250048_SB311_uv.dppp.MS_b8783fe7.tar",
        "srm://srm.grid.sara.nl:8443/pnfs/grid.sara.nl/data/lofar/ops/projects/lc2_020/250048/L250048_SB312_uv.dppp.MS_eef33b5d.tar",
        "srm://srm.grid.sara.nl:8443/pnfs/grid.sara.nl/data/lofar/ops/projects/lc2_020/250048/L250048_SB313_uv.dppp.MS_7cfeb1b2.tar",
        "srm://srm.grid.sara.nl:8443/pnfs/grid.sara.nl/data/lofar/ops/projects/lc2_020/250048/L250048_SB314_uv.dppp.MS_fc3f8ad6.tar"
      ]
}
```

### Download
To download files from the LTA to a HPC cluster, perform the request (note the output `surls` of the previous request is the input `paths` of this request). The webhook is optional.

__POST__: /download (lofar-download)
```json
{
  "id": "download",
  "cmd": {
    "src": {
      "paths": [
        "srm://srm.grid.sara.nl:8443/pnfs/grid.sara.nl/data/lofar/ops/projects/lc2_020/250048/L250048_SB311_uv.dppp.MS_b8783fe7.tar",
        "srm://srm.grid.sara.nl:8443/pnfs/grid.sara.nl/data/lofar/ops/projects/lc2_020/250048/L250048_SB312_uv.dppp.MS_eef33b5d.tar",
        "srm://srm.grid.sara.nl:8443/pnfs/grid.sara.nl/data/lofar/ops/projects/lc2_020/250048/L250048_SB313_uv.dppp.MS_7cfeb1b2.tar",
        "srm://srm.grid.sara.nl:8443/pnfs/grid.sara.nl/data/lofar/ops/projects/lc2_020/250048/L250048_SB314_uv.dppp.MS_fc3f8ad6.tar"
      ]
    },
    "dest": {
      "host": "pro.cyfronet.pl",
      "path": "/net/archive/groups/plggprocess/bench"
    },
    "credentials": {
      "username": "plgcushing"
    },
    "options": {
      "partitions": 4,
      "parallelism": 1
    },
    "webhook": {
      "method": "POST",
      "url": "...",
      "headers": {
        "x-access-token": "..."
      }
    }
  }
}
```

Based on the `host`, the `username` and `path` properties needs be adjusted. Also, adjust the `partitions` (number of files __per__ download partition) and `parallelism` (number of download processes) to the number of files accordingly.

When not providing a `credentials.password`, the SSH certificate will be used `/ssh/id_rsa` for authentication. If a password is provided, SSH will be authenticated using the password.
