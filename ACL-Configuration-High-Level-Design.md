# Draft. Under development
# ACL Configuration in SONiC
# High Level Design Document
### Revision 0.1

# List of Tables

###### Table 1: Revision
|    Rev    |    Date    |    Author                |    Change Description    |
|-----------|------------|--------------------------|--------------------------|
|    0.1    |            |    Oleksandr Ivantsiv    |    Initial version       |

# About this Manual
This document provides general information about the ACL configuration implementation in SONiC.
# Scope
This document describes the high-level design of the ACL configuration.
## 1.1 System Chart
Following diagram describes a top level overview of the SONiC ACL configuration components:
![](https://github.com/oleksandrivantsiv/SONiC/blob/gh-pages/images/acl_conf_hld/system_chart.png)
# 2 Subsystem Requirements Overview
TODO: Reference to page with requirements
# 2.1 Requirements implementation schedule
Requirement| Implementation Phase |Release date | Comment |
-----------|----------------------|-------------|---------|
ACL full update | Phase 0 | 09.2017
ACL incremental update | Phase 1 | 09.2017
LAG/VLAN interface binds | Phase 2 | 10.2017 | Requirements should be clarified. Additional design session required.
ACL rule and binding dynamic configuration through CLI | Phase 3
# 3 Modules Design
## 3.1 Phase 0 and 1
### 3.1.1 Modules that need to be modified or added
#### 3.1.1.1 Config DB
ACL configuration should be move into Config DB. Orchagent should subscribe to Config DB instead of APP BD. All ACL configuration will be removed from APP DB.
##### 3.1.1.1.1 Config DB schema
###### 3.1.1.1.1.1 ACL_TABLE
Schema is the same as it was in APP DB. 
```
key           = ACL_TABLE:name          ; acl_table_name must be unique
;field        = value
policy_desc   = 1*255VCHAR              ; name of the ACL policy table description
type          = "mirror"/"l3"           ; type of acl table, every type of
                                        ; table defines the match/action a
                                        ; specific set of match and actions.
ports         = [0-max_ports]*port_name ; the ports to which this ACL
                                        ; table is applied, can be empty
                                        ; value annotations. Supports physical port.
port_name     = 1*64VCHAR               ; name of the port, must be unique
max_ports     = 1*5DIGIT                ; number of ports supported on the chip
```
###### 3.1.1.1.1.2 MIRROR_SESSION
Schema is the same as it was in APP DB. Table name changed from PORT_MIRROR_TABLE to MIRROR_SESSION.
```
key       = MIRROR_SESSION:mirror_session_name    ; mirror_session_name is      
                                                  ; unique session 
                                                  ; identifier
; field   = value
status    = "active/inactive"   ; Session state.
src_ip    = <ip_addr>           ; Optional. Session souce IP address                    
dst_ip    = <ip_addr>           ; Session destination IP address
gre_type  = <uint16_t>          ; Optional. Session GRE protocol type
dscp      = <uint8_t>           ; Optional. Session DSCP
ttl       = <uint8_t>           ; Session TTL
queue     = <uint8_t>           ; Optional. Session output queue
```
If optional value is not specified it will be filled with platform dependent default.
###### 3.1.1.1.1.3 ACL_RULE
Schema is the same as it was in APP DB. Table name changed from ACL_RULE_TABLE to ACL_RULE.
```
key: ACL_RULE:table_name:rule_name   ; key of the rule entry in the table,
                                           ; seq is the order of the rules
                                           ; when the packet is filtered by the
                                           ; ACL "policy_name".
                                           ; A rule is always assocaited with a
                                           ; policy.

;field        = value
priority      = 1*3DIGIT                   ; rule priority. Valid values range
                                           ; could be platform dependent

packet_action = "forward"/"drop"/"mirror"  ; action when the fields are
                                           ; matched (mirror action only
                                           ; available to mirror acl table
                                           ; type)

mirror_action = 1*255VCHAR                 ; refer to the mirror session
                                           ; (only available to mirror acl
                                           ; table type)

ether_type    = h16                        ; Ethernet type field

ip_type       = ip_types                   ; options of the l2_protocol_type
                                           ; field. Only v4 is support for
                                           ; this stage.

ip_protocol   = h8                         ; options of the l3_protocol_type field

src_ip        = ipv4_prefix                ; options of the source ipv4
                                           ; address (and mask) field

dst_ip        = ipv4_prefix                ; options of the destination ipv4
                                           ; address (and mask) field

l4_src_port   = port_num                   ; source L4 port or the
l4_dst_port   = port_num                   ; destination L4 port

l4_src_port_range = port_num_L-port_num_H  ; source ports range of L4 ports field
l4_dst_port_range = port_num_L-port_num_H  ; destination ports range of L4 ports field

tcp_flags     = h8/h8                      ; TCP flags field and mask
dscp          = h8                         ; DSCP field (only available for mirror
                                           ; table type)

;value annotations
ip_types = any | ip | ipv4 | ipv4any | non_ipv4 | ipv6any | non_ipv6
port_num      = 1*5DIGIT   ; a number between 0 and 65535
port_num_L    = 1*5DIGIT   ; a number between 0 and 65535,
                           ; port_num_L < port_num_H
port_num_H    = 1*5DIGIT   ; a number between 0 and 65535,
                           ; port_num_L < port_num_H
ipv6_prefix   =                 6( h16 ":" ) ls32
   /                       "::" 5( h16 ":" ) ls32
   / [               h16 ] "::" 4( h16 ":" ) ls32
   / [ *1( h16 ":" ) h16 ] "::" 3( h16 ":" ) ls32
   / [ *2( h16 ":" ) h16 ] "::" 2( h16 ":" ) ls32
   / [ *3( h16 ":" ) h16 ] "::"    h16 ":"   ls32
   / [ *4( h16 ":" ) h16 ] "::"              ls32
   / [ *5( h16 ":" ) h16 ] "::"              h16
   / [ *6( h16 ":" ) h16 ] "::"
h8          = 1*2HEXDIG
h16         = 1*4HEXDIG
ls32        = ( h16 ":" h16 ) / IPv4address
ipv4_prefix = dec-octet "." dec-octet "." dec-octet "." dec-octet “/” %d1-32
dec-octet   = DIGIT                     ; 0-9
                / %x31-39 DIGIT         ; 10-99
                / "1" 2DIGIT            ; 100-199
                / "2" %x30-34 DIGIT     ; 200-249
```

#### 3.1.1.3 SWSS
#### 3.1.1.3.1 Orchagent
Orchagent should subscribe to Config DB instead of APP DB. As far as DB schema remains the same only the following changes should be performed:
- Add Config DB connector to OrchDaemon.
- Pass Config DB connector to AclOrch and EverflowOrch classes.
- Rename ACL_RULE_TABLE to ACL_RULE.
- Rename PORT_MIRROR_TABLE to MIRROR_SESSION.
- “src_ip”, “gre_type”, “dscp”, "ttl", and “queue” fields in MIRROR_SESSION table will become optional. If fields are not specified in Config DB orchagent will fill them with platform dependent default values.
#### 3.1.1.4 Minigraph parser
Minigraph parser should be extended to convert configuration from the minigraph to Config DB schema and write it directly to Config DB.
#### 3.1.1.5 ACL loader
ACL Loader is a tool that loads ACL rules from ACL Definition File, and translate them into ConfigDB schema. It will then write them into config DB after clear corresponding ACL tables, or compared them to the current value in config DB and do addition, deletion and modification correspondingly. In either scenario, it can be assumed that ACL table and mirror session have already been set up in config DB, and rules that don’t match any existing table could be ignored.

ACL loader utility will be implemented based on translate_acl. translate_acl utility will be removed.
#### 3.1.1.5.1 ACL loader interface
```
acl-loader
Usage: acl-loader [OPTIONS] COMMAND [ARGS]...

  Utility to operate with ACL rule

Options:
  --help  Show this message and exit.

Commands:
  show            Print existing ACL rules.
  install <file>  Install new ACL rules from file. This command will remove all existing ACL rules.
  update <file>   Update ACL rules. This command will compare ACL rules from given file with existing and do corresponding 
                  addition, deletion or modification.
```
# 4 Flows
## 4.1 Create ACL table/Mirror session from minigraph
![](https://github.com/oleksandrivantsiv/SONiC/blob/gh-pages/images/acl_conf_hld/minigrapth_parser.png)
## 4.2 Install ACL rules
![](https://github.com/oleksandrivantsiv/SONiC/blob/gh-pages/images/acl_conf_hld/acl_loader_install.png)
## 4.3 Update ACL rules
![](https://github.com/oleksandrivantsiv/SONiC/blob/gh-pages/images/acl_conf_hld/acl_loader_update.png)