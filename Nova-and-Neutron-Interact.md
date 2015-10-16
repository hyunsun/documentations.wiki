### How Nova calls Neutron API
Nova scheduler selects one compute node when it gets a new instance request. Then the nova-compute running on the selected compute node calls `self.network_api.allocate_for_instance` eventually for a network resource for the new VM. `self.network_api` here is set to the the interface to Neturon if you set `network_api_class` in `nova.conf` properly.

```python
class ComputeManager(manager.Manager):
    def __init__(self, compute_driver=None, *args, **kwargs):
        self.network_api = network.API()
```

nova/network/\__init__.py
```python
def API(skip_policy_check=False):
    network_api_class = oslo_config.cfg.CONF.network_api_class
    if 'quantumv2' in network_api_class:
        network_api_class = network_api_class.replace('quantumv2', 'neutronv2')
    cls = importutils.import_class(network_api_class)
    return cls(skip_policy_check=skip_policy_check)
```

/etc/nova/nova.conf
```ini
network_api_class = nova.network.neutronv2.api.API
``` 




