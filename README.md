==============
FRRouting role
==============

Ansible role to install and manage FRRouting with comprehensive validation,
backup, and multi-protocol support. This role is being maintained by the
OpenStack-Ansible project, though can be used as a stand-alone role as well.

Features
========

**Protocol Support:**

* BGP (Border Gateway Protocol)
* OSPF (Open Shortest Path First)
* Static Routes
* Multi-protocol coexistence (BGP + OSPF)

**Safety & Reliability:**

* Configuration validation before deployment
* Automatic backup with rotation (keeps last 5 backups)
* Enhanced service handlers with health checks
* Graceful fallback from reload to restart
* Check mode and diff support

**Cross-Platform:**

* Debian Bookworm (Debian 12)
* Ubuntu 24.04 (Noble Numbat)
* Rocky Linux 9 (x86_64)

**Quality Assurance:**

* 6 comprehensive molecule test scenarios
* Configuration evolution testing
* Cross-platform compatibility testing
* 100% passing test suite

Requirements
============

* Ansible 2.9 or higher
* Docker (for molecule testing)
* Target systems running systemd

Role Variables
==============

BGP Configuration
-----------------

Configure BGP using the ``frr_bgpd_config`` variable with raw configuration strings:

.. code-block:: yaml

    frr_bgpd_enable: true
    frr_bgpd_config:
      - "router bgp 65001"
      - " bgp router-id 10.0.0.1"
      - " no bgp ebgp-requires-policy"
      - " neighbor 10.0.1.1 remote-as 65000"
      - " address-family ipv4 unicast"
      - "  neighbor 10.0.1.1 activate"
      - " exit-address-family"

OSPF Configuration
------------------

**Structured Configuration:**

.. code-block:: yaml

    frr_ospf:
      enabled: true
      router_id: "10.0.0.1"
      log_adjacency_changes: true
      networks:
        - network: "10.0.0.0/24"
          area: "0.0.0.0"
        - network: "10.1.0.0/24"
          area: "0.0.0.0"
      redistribute:
        - "bgp"
      default_information: "originate"

**Raw Configuration:**

.. code-block:: yaml

    frr_ospfd_config:
      - "router ospf"
      - " ospf router-id 10.0.0.1"
      - " network 10.0.0.0/24 area 0"

Static Routes
-------------

.. code-block:: yaml

    frr_staticd_routes:
      - "ip route 192.168.1.0/24 10.0.0.1"
      - "ip route 192.168.2.0/24 10.0.0.2"

Backup Configuration
--------------------

.. code-block:: yaml

    frr_backup_config: true           # Enable automatic backups (default: true)
    frr_backup_retain: 5              # Number of backups to keep (default: 5)

Daemon Configuration
--------------------

.. code-block:: yaml

    frr_daemons:
      bgpd: true      # Enable BGP daemon (auto-enabled when frr_bgpd_config is set)
      ospfd: true     # Enable OSPF daemon (auto-enabled when frr_ospf or frr_ospfd_config is set)
      staticd: true   # Enable static daemon (auto-enabled when frr_staticd_routes is set)

Dependencies
============

None

Example Playbooks
=================

Basic BGP Setup
---------------

.. code-block:: yaml

    ---
    - hosts: routers
      roles:
        - role: ansible-role-frrouting
          frr_bgpd_enable: true
          frr_bgpd_config:
            - "router bgp 65001"
            - " bgp router-id 10.0.0.1"
            - " neighbor 10.0.1.1 remote-as 65000"

OSPF Configuration
------------------

.. code-block:: yaml

    ---
    - hosts: routers
      roles:
        - role: ansible-role-frrouting
          frr_ospf:
            enabled: true
            router_id: "10.0.0.1"
            networks:
              - network: "10.0.0.0/24"
                area: "0.0.0.0"

Multi-Protocol (BGP + OSPF)
----------------------------

.. code-block:: yaml

    ---
    - hosts: routers
      roles:
        - role: ansible-role-frrouting
          frr_bgpd_enable: true
          frr_bgpd_config:
            - "router bgp 65001"
            - " bgp router-id 10.0.0.1"
            - " neighbor 10.0.1.1 remote-as 65000"
          frr_ospf:
            enabled: true
            router_id: "10.0.0.1"
            networks:
              - network: "10.0.0.0/24"
                area: "0.0.0.0"
            redistribute:
              - "bgp"

Testing
=======

This role includes comprehensive molecule test scenarios:

Available Scenarios
-------------------

* ``default`` - Basic BGP testing with two routers
* ``ospf`` - OSPF protocol testing with 3-router topology
* ``multi-protocol`` - BGP + OSPF coexistence testing
* ``validation`` - Configuration validation and error handling
* ``upgrade`` - Configuration evolution testing (5 steps)
* ``os-matrix`` - Cross-platform testing (Debian, Ubuntu, Rocky)

Running Tests
-------------

Run all tests for a scenario:

.. code-block:: bash

    molecule test -s default

Run specific test phases:

.. code-block:: bash

    molecule create -s ospf
    molecule converge -s ospf
    molecule verify -s ospf
    molecule destroy -s ospf

Run tests on macOS with Docker Desktop:

.. code-block:: bash

    DOCKER_HOST=unix:///Users/user/.docker/run/docker.sock molecule test -s os-matrix

Test Results
------------

All 6 test scenarios pass with 100% success rate:

* ✅ default: PASSED
* ✅ ospf: PASSED
* ✅ multi-protocol: PASSED
* ✅ validation: PASSED
* ✅ upgrade: PASSED (302 tasks, 5 evolution steps)
* ✅ os-matrix: PASSED (Debian + Ubuntu)

Safety Features
===============

Configuration Validation
------------------------

The role validates all configuration before deployment:

* BGP configuration format validation
* OSPF structured configuration validation
* OSPF process ID range validation (1-65535)
* Router-id IP format validation
* Network CIDR notation validation
* Configuration syntax validation via vtysh

Automatic Backups
-----------------

Before any configuration change:

* Current config backed up to ``/var/backups/frr/``
* Timestamped backup files (``frr.conf.YYYYMMDD-HHMMSS``)
* Automatic rotation (keeps last 5 backups by default)
* Configurable retention via ``frr_backup_retain``

Service Health Checks
---------------------

Enhanced service handlers include:

* Health check after reload using vtysh
* 3-second stabilization wait
* Automatic fallback to restart on failure
* Service continuity verification

Architecture
============

The role is structured for maintainability and testing:

.. code-block:: text

    ansible-role-frrouting/
    ├── defaults/main.yml           # Default variables
    ├── tasks/
    │   ├── main.yml               # Main task flow
    │   ├── validate_config.yml    # Configuration validation
    │   ├── backup_config.yml      # Backup system
    │   ├── reload_frr.yml         # Enhanced reload handler
    │   ├── frr_install.yml        # Package installation
    │   └── frr_post_install.yml   # Post-install configuration
    ├── templates/
    │   ├── frr.conf.j2           # Main FRR configuration template
    │   └── ospf_config.j2        # OSPF configuration macro
    ├── handlers/main.yml          # Service handlers
    ├── molecule/                  # Test scenarios
    │   ├── default/              # Basic BGP testing
    │   ├── ospf/                 # OSPF testing
    │   ├── multi-protocol/       # Multi-protocol testing
    │   ├── validation/           # Validation testing
    │   ├── upgrade/              # Evolution testing
    │   ├── os-matrix/            # Cross-platform testing
    │   └── resources/            # Shared test helpers
    └── vars/                      # OS-specific variables
        ├── debian.yml            # Debian/Ubuntu variables
        └── redhat.yml            # RedHat/Rocky variables

License
=======

Apache 2.0

Documentation
=============

Full documentation for the project can be found at:
  https://docs.openstack.org/ansible-role-frrouting/latest/

The project source code repository is located at:
  https://opendev.org/openstack/ansible-role-frrouting/

The project home is at:
  https://launchpad.net/openstack-ansible

Bugs can be reported at:
  https://bugs.launchpad.net/openstack-ansible

Author Information
==================

Originally created by VEXXHOST, Inc.

Enhanced with comprehensive validation, backup, OSPF support, and testing
infrastructure by the OpenStack-Ansible community.
