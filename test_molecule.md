[//]: # ( vim: set wrap : )

# Molecule testing

## Requirements (Client)

Install [hatch](https://github.com/pypa/hatch) into your OS.

Install one-deploy requirements using the included Makefile:

```shell
make requirements
```

Use hatch to (re)create the "default" venv:

```shell
hatch env prune
hatch env create
```

Enter the "default" venv:

```shell
hatch shell
```

Check ansible version:

```shell
ansible-playbook --version | head -n1
ansible-playbook [core 2.16.14]
```

> [!WARNING]
> For the `ceph-hci` scenario you should use the "ceph" hatch venv.

Continue in the venv! :hugs:

## Requirements (Server)

To deploy Molecule integration environments (`ceph-hci`, `passenger-ha`, ...) you will need a working
OpenNebula instance with pre-configured networking and pre-installed OS images and VM templates.

> [!NOTE]
> You can download OS images and VM templates from OpenNebula's [Public Marketplace](https://marketplace.opennebula.io/appliance).

Download (and rename) VM templates and OS images into your OpenNebula instance:

- `Ubuntu 24.04` -> `ubuntu2404`
- `Ubuntu 22.04` -> `ubuntu2204`
- `AlmaLinux 9` -> `alma9`
- `AlmaLinux 8` -> `alma8`

## Configuration

Create the `.env.yml` file in your `one-deploy`'s root directory, with the following content (you can use `.env.yml.sample` as a template):

```yaml
ONE_HOST: http://localhost:2633/RPC2
ONE_USER: oneadmin
ONE_PSWD: opennebula
ONE_TOKEN: example:example
ONE_VNET: service
ONE_SUBNET: 172.20.0.0/16
ONE_RANGE1: 172.20.86.100 4
ONE_RANGE2: 172.20.86.104 4
ONE_RANGE3: 172.20.86.108 4
```

- Provide OpenNebula endpoint and credentials.
- Provide your support token (optional).
- Customize VNET name, subnet and IP ranges.

## Converging Environments

To list all available environments/tests:

```
molecule list
```

```shell
~/one-deploy $ molecule list
INFO     Running ceph-hci > list
INFO     Running federation > list
INFO     Running federation-ha > list
INFO     Running prometheus-ha > list
INFO     Running ssl-ha > list
                   ╷             ╷                  ╷               ╷         ╷
  Instance Name    │ Driver Name │ Provisioner Name │ Scenario Name │ Created │ Converged
╶──────────────────┼─────────────┼──────────────────┼───────────────┼─────────┼───────────╴
  ceph-hci-f1      │ default     │ ansible          │ ceph-hci      │ false   │ false
  ceph-hci-n1      │ default     │ ansible          │ ceph-hci      │ false   │ false
  ceph-hci-n2      │ default     │ ansible          │ ceph-hci      │ false   │ false
  federation-f1    │ default     │ ansible          │ federation    │ false   │ false
  federation-f2    │ default     │ ansible          │ federation    │ false   │ false
  federation-f3    │ default     │ ansible          │ federation    │ false   │ false
  federation-ha-f1 │ default     │ ansible          │ federation-ha │ false   │ false
  federation-ha-f2 │ default     │ ansible          │ federation-ha │ false   │ false
  federation-ha-f3 │ default     │ ansible          │ federation-ha │ false   │ false
  federation-ha-f4 │ default     │ ansible          │ federation-ha │ false   │ false
  prometheus-ha-f1 │ default     │ ansible          │ prometheus-ha │ false   │ false
  prometheus-ha-f2 │ default     │ ansible          │ prometheus-ha │ false   │ false
  prometheus-ha-f3 │ default     │ ansible          │ prometheus-ha │ false   │ false
  prometheus-ha-f4 │ default     │ ansible          │ prometheus-ha │ false   │ false
  ssl-ha-f1        │ default     │ ansible          │ ssl-ha        │ false   │ false
  ssl-ha-f2        │ default     │ ansible          │ ssl-ha        │ false   │ false
  ssl-ha-f3        │ default     │ ansible          │ ssl-ha        │ false   │ false
  ssl-ha-f4        │ default     │ ansible          │ ssl-ha        │ false   │ false
```

To deploy the `ceph-hci` environment:

```shell
~/one-deploy $ molecule converge -s ceph-hci
```

If everything goes well, you should be able to log in and examine the environment:

```shell
~/one-deploy $ molecule list -s ceph-hci
INFO     Running ceph-hci > list
                ╷             ╷                  ╷               ╷         ╷
  Instance Name │ Driver Name │ Provisioner Name │ Scenario Name │ Created │ Converged
╶───────────────┼─────────────┼──────────────────┼───────────────┼─────────┼───────────╴
  ceph-hci-f1   │ default     │ ansible          │ ceph-hci      │ true    │ true
  ceph-hci-n1   │ default     │ ansible          │ ceph-hci      │ true    │ true
  ceph-hci-n2   │ default     │ ansible          │ ceph-hci      │ true    │ true
```

```shell
$ onevm ssh ceph-hci-f1
```

## Destroying environments

To destroy a specific environment:

```shell
~/one-deploy $ molecule destroy -s ceph-hci
```

```shell
~/one-deploy $ molecule list -s ceph-hci
INFO     Running ceph-hci > list
                ╷             ╷                  ╷               ╷         ╷
  Instance Name │ Driver Name │ Provisioner Name │ Scenario Name │ Created │ Converged
╶───────────────┼─────────────┼──────────────────┼───────────────┼─────────┼───────────╴
  ceph-hci-f1   │ default     │ ansible          │ ceph-hci      │ false   │ false
  ceph-hci-n1   │ default     │ ansible          │ ceph-hci      │ false   │ false
  ceph-hci-n2   │ default     │ ansible          │ ceph-hci      │ false   │ false
```

To destroy all available environments:

```shell
~/one-deploy $ molecule destroy --all
```
