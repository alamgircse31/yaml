# Ansible Inventory Configuration Examples

This document demonstrates how the same nested Ansible inventory structure is represented across JSON, TOML, INI, and XML formats.

## YAML

```yaml
leafs:
  hosts:
    leaf01:
      ansible_host: 192.0.2.100
    leaf02:
      ansible_host: 192.0.2.110

spines:
  hosts:
    spine01:
      ansible_host: 192.0.2.120
    spine02:
      ansible_host: 192.0.2.130
	security:
	  enabled: true
	  allowed_roles: 
	    - admin
	    - editor

network:
  children:
    leafs:
    spines:

webservers:
  hosts:
    webserver01:
      ansible_host: 192.0.2.140
    webserver02:
      ansible_host: 192.0.2.150

datacenter:
  children:
    network:
    webservers:

ops: 
  children:
    network:
    webservers:	
```

## 1. JSON

```json
{
  "leafs": {
    "hosts": {
      "leaf01": { "ansible_host": "192.0.2.100" },
      "leaf02": { "ansible_host": "192.0.2.110" }
    }
  },
  "spines": {
    "hosts": {
      "spine01": { "ansible_host": "192.0.2.120" },
      "spine02": {
        "ansible_host": "192.0.2.130",
        "security": {
          "enabled": true,
          "allowed_roles": ["admin", "editor"]
        }
      }
    }
  },
  "network": {
    "children": {
      "leafs": null,
      "spines": null
    }
  },
  "webservers": {
    "hosts": {
      "webserver01": { "ansible_host": "192.0.2.140" },
      "webserver02": { "ansible_host": "192.0.2.150" }
    }
  },
  "datacenter": {
    "children": {
      "network": null,
      "webservers": null
    }
  },
  "ops": {
    "children": {
      "network": null,
      "webservers": null
    }
  }
}
```

## 2. TOML

```toml
[leafs.hosts.leaf01]
ansible_host = "192.0.2.100"

[leafs.hosts.leaf02]
ansible_host = "192.0.2.110"

[spines.hosts.spine01]
ansible_host = "192.0.2.120"

[spines.hosts.spine02]
ansible_host = "192.0.2.130"

[spines.hosts.spine02.security]
enabled = true
allowed_roles = ["admin", "editor"]

[network.children]
leafs = {}
spines = {}

[webservers.hosts.webserver01]
ansible_host = "192.0.2.140"

[webservers.hosts.webserver02]
ansible_host = "192.0.2.150"

[datacenter.children]
network = {}
webservers = {}

[ops.children]
network = {}
webservers = {}
```

## 3. INI (Ansible Format)

```ini
[leafs]
leaf01 ansible_host=192.0.2.100
leaf02 ansible_host=192.0.2.110

[spines]
spine01 ansible_host=192.0.2.120
spine02 ansible_host=192.0.2.130 security='{"enabled": true, "allowed_roles": ["admin", "editor"]}'

[webservers]
webserver01 ansible_host=192.0.2.140
webserver02 ansible_host=192.0.2.150

[network:children]
leafs
spines

[datacenter:children]
network
webservers

[ops:children]
network
webservers
```

## 4. XML

```xml
<?xml version="1.0" encoding="UTF-8"?>
<inventory>
  <leafs>
    <hosts>
      <leaf01>
        <ansible_host>192.0.2.100</ansible_host>
      </leaf01>
      <leaf02>
        <ansible_host>192.0.2.110</ansible_host>
      </leaf02>
    </hosts>
  </leafs>
  <spines>
    <hosts>
      <spine01>
        <ansible_host>192.0.2.120</ansible_host>
      </spine01>
      <spine02>
        <ansible_host>192.0.2.130</ansible_host>
        <security>
          <enabled>true</enabled>
          <allowed_roles>
            <role>admin</role>
            <role>editor</role>
          </allowed_roles>
        </security>
      </spine02>
    </hosts>
  </spines>
  <network>
    <children>
      <leafs />
      <spines />
    </children>
  </network>
  <webservers>
    <hosts>
      <webserver01>
        <ansible_host>192.0.2.140</ansible_host>
      </webserver01>
      <webserver02>
        <ansible_host>192.0.2.150</ansible_host>
      </webserver02>
    </hosts>
  </webservers>
  <datacenter>
    <children>
      <network />
      <webservers />
    </children>
  </datacenter>
  <ops>
    <children>
      <network />
      <webservers />
    </children>
  </ops>
</inventory>
```
