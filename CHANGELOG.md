cookbook-rb-intrusion CHANGELOG
===============

## 4.2.7

  - Miguel Negrón
    - [3eeca2e] Merge pull request #74 from redBorder/improvement/#28026_cookbook_sbom_deps
  - manegron
    - [0379c35] Add the cookbook dependencies and the installed packages to the SBOM

## 4.2.6

  - Miguel Negrón
    - [cf40aa7] Merge pull request #73 from redBorder/improvement/#28023_actions_node24
  - manegron
    - [a07e9a7] Update the pinned actions to their Node 24 versions

## 4.2.5

  - Miguel Negrón
    - [d596541] Merge pull request #69 from redBorder/improvement/#27985_pin_ci_tools
  - manegron
    - [fa3f389] Pin the CI tools and restrict the workflow token

## 4.2.4

  - Miguel Negrón
    - [4a390e4] Merge pull request #68 from redBorder/bugfix/#27960_sudoers_monitor
  - manegron
    - [61cb19f] Remove the sudoers entries of rb-monitor and the duplicated copy

## 4.2.3

  - Miguel Negrón
    - [946f624] Merge pull request #67 from redBorder/bugfix/#27944_hub_hosts_entry
  - manegron
    - [12316a7] Resolve redborder-hub on the intrusion sensor

## 4.2.2

  - Miguel Negrón
    - [b8d6a01] Merge pull request #66 from redBorder/bugfix/rpm_release
  - manegron
    - [b8d6a01] Use the same RPM release as the other cookbooks

## 4.2.1

  - Miguel Negrón
    - [2a3636a] Merge pull request #65 from redBorder/feature/sbom
  - manegron
    - [2a3636a] Generate the SBOM and the vulnerability report of each release

## 4.2.0

  - Miguel Negrón
    - [d148f1e] Merge pull request #63 from redBorder/improvement/#27550_add_redborder_logo_to_motd
  - manegron
    - [d148f1e] Merge pull request #63 from redBorder/improvement/#27550_add_redborder_logo_to_motd
    - [946a68f] Add redborder logo and docs link to motd

## 4.1.0



## 4.0.0

  - Miguel Negrón
    - [ac64818] Merge pull request #61 from redBorder/improvement/#27292_migrate_to_cinc
  - manegron
    - [ac64818] Merge pull request #61 from redBorder/improvement/#27292_migrate_to_cinc
    - [3d77276] Migrate to cinc

## 3.0.0

  - Miguel Negrón
    - [3deee46] Merge pull request #60 from redBorder/Feature/#49_implement_redborder_satellite
  - Juan Soto
    - [3717614] Fix rescue alignment in hub registration lookup
    - [6b6b148] Keep cookbook version at 2.1.0
    - [532390e] Add redborder-satellite configuration

## 2.1.0

  - nilsver
    - [2dabd57] Replace rb-exporter with rb-flow-agent
    - [c9537eb] Require cookbook-rb-flow-agent
    - [2ee882f] remove require

## 2.0.1

  - Jose Jimenez
    - [ff0eb01] Add http_endpoint & trap_sink variable (#56)

## 2.0.0

  - Miguel Negrón
    - [e57b2ff] Merge pull request #54 from redBorder/improvement/#26884_remove_ruby_2_7_5
  - manegron
    - [e57b2ff] Merge pull request #54 from redBorder/improvement/#26884_remove_ruby_2_7_5
    - [27038e7] Merge branch 'development' into improvement/#26884_remove_ruby_2_7_5
    - [c935da2] Remove ruby-2.7.5

## 1.4.0

  - Miguel Negrón
    - [cef54ed] Merge pull request #53 from redBorder/improvement/#26867_reduce_chef_server_queries
  - manegron
    - [cef54ed] Merge pull request #53 from redBorder/improvement/#26867_reduce_chef_server_queries
    - [9ee8590] Reduce chef server queries

## 1.3.14

  - Miguel Negrón
    - [ff8860c] Merge pull request #52 from redBorder/improvement/#26794_disable_clamd_by_defaul
  - manegron
    - [ff8860c] Merge pull request #52 from redBorder/improvement/#26794_disable_clamd_by_defaul
    - [b72a7a0] Disable clamav by default

## 1.3.13

  - manegron
    - [2fc353d] Increase max limit mem for redborder-monitor

## 1.3.12

  - manegron
    - [f175474] Upload cookbook only if opscode-erchef is active

## 1.3.11

  - nverschaeve
    - [5bb1059] optimize search
    - [b4b5d16] map node names to their ip

## 1.3.10

  - manegron
    - [d178721] Bump version

## 1.3.9

  - manegron
    - [060bde1] Add rescue

## 1.3.8

  - manegron
    - [a723cd4] Add rescue on load role
    - [c5fb749] We dont need to get the namespaces in intrusion (#44)
  - David Vanhoucke
    - [ee08658] bump version
  - Miguel Negrón
    - [c5fb749] We dont need to get the namespaces in intrusion (#44)

## 1.3.7

  - Miguel Negrón
    - [c5fb749] We dont need to get the namespaces in intrusion (#44)

## 1.3.6

  - nilsver
    - [abc5c15] move databag to rBglobal

## 1.3.5

  - nilsver
    - [c8cb10a] revert changes

## 1.3.4

  - nilsver
    - [45d6da8] move databag ssh to rBglobal

## 1.3.3

  - ljblancoredborder
    - [2b469f8] template /etc/hosts

## 1.3.2

  - jnavarrorb
    - [cc0e4fc] Remove cookbook-cron from depends

## 1.3.1

  - jnavarrorb
    - [cac6fcd] Remove executable permissions on non-executable files

## 1.3.0

  - Miguel Álvarez
    - [af7670e] Update watchdog_020-check-snort.sh.erb
    - [7420e55] Update motd.erb
    - [d9d6245] Add cpu watchdog
    - [1ebd440] Add cpu check
    - [59e01d4] Add watchdog for snort3

## 1.2.7

  - nilsver
    - [f7702f6] remove flush cache

## 1.2.6

  - Rafael Gomez
    - [2b05efc] remove outdated metadata cleanup task and flush_cache from chef-client upgrade

## 1.2.5

  - nilsver
    - [df1596e] add check every 24h to clean metadata

## 1.2.4

  - Miguel Alvarez
    - [70ff4ce] redBorder intrusion GeoIP Reputation (#12)

## 1.2.3

  - nilsver
    - [25ed3a5] fix registering with domainname
    - [e518387] fix registering with domainname

## 1.2.2

  - Miguel Alvarez
    - [a6e48fe] Raw view for intrusion sensor (#11)
    - [1f8b2b4] Feature/apply update job intrusion (#10)

## 1.2.1

  - Miguel Alvarez
    - [1f8b2b4] Feature/apply update job intrusion (#10)

## 1.2.0

  - David Vanhoucke
    - [2fe01d4] remove sleep and puts command
  - Miguel Alvarez
    - [0561c7c] Add intrusioncp sensor type

## 1.1.2

  - jnavarrorb
    - [84e3329] Fix empty string

## 1.1.1

  - nilsver
    - [b2af11e] configure monitor in cookbook

## 1.1.0

  - nilsver
    - [cb0f3ee] cleaner lint
    - [45f89f1] lint
    - [00ffb77] add check for file
    - [769237c] fix cdomain
