Here is a small example how a cluster configuration for an SCST iSCSI setup can look like:

```
node 1: node1 \
        attributes standby=off local_iscsi_targets="iqn.2016-06.com.example:scst.1"
node 2: node2 \
        attributes standby=off local_iscsi_targets="iqn.2016-06.com.example:scst.2"
primitive p_IP_tgt1-net10 IPaddr2 \
    op monitor interval=10s \
    params cidr_netmask=24 iflabel=TG1 ip=10.1.2.200
primitive p_IP_tgt2-net10 IPaddr2 \
    op monitor interval=10s \
    params cidr_netmask=24 iflabel=TG2 ip=10.1.2.201
primitive p_iSCSILun_lun1 ocf:custom:SCSTLogicalUnit \
    op start timeout=60s interval=0 \
    op monitor interval=30s timeout=60s role=Slave \
    op monitor interval=20s timeout=60s role=Master \
    op stop timeout=180s interval=0 \
    op demote timeout=180s interval=0 on-fail=fence \
    params 2: rule #uname eq node1 target_id="iqn.2016-06.com.example:scst.1" \
    params 3: rule #uname eq node2 target_id="iqn.2016-06.com.example:scst.2" \
    params 1: alua_tpg="node1 node2" lun=1 path="/dev/rbd/spin1/demo1" product_id=demo1_spin1 device_handler=vdisk_fileio additional_parameters="write_through=0 nv_cache=1 rotational=0" allowed_initiators="none iqn.1993-08.org.debian:01:23cba05babd8" \
    meta is-managed=true
primitive p_iSCSITarget_tgt1 ocf:custom:SCSTTarget \
    op start timeout=60s interval=0 \
    op monitor interval=20s timeout=60s \
    op stop timeout=180s interval=0 \
    params 3: rule #uname eq node1 id="iqn.2016-06.com.example:scst.1" iscsi_portals=10.10.10.200 \
    params 2: rule #uname eq node2 id="iqn.2016-06.com.example:scst.2" iscsi_portals=10.10.10.201 \
    params 1: additional_parameters="QueuedCommands=8 NopInInterval=10 NopInTimeout=10"
primitive p_iscsi-scstd ocf:custom:iscsi-scstd \
    params binary="/usr/local/sbin/iscsi-scstd" \
    op start timeout=60s interval=0 \
    op stop timeout=60s interval=0 \
    op monitor interval=10s timeout=20s
primitive p_rbd_lun1 ocf:custom:rbd \
    op start interval=0s timeout=60s \
    op monitor interval=30s timeout=60s \
    op stop interval=0s timeout=300s \
    params name=demo1 pool=spin1 \
    meta is-managed=true
ms ms_iSCSILun_lun1 p_iSCSILun_lun1 \
    meta interleave=true notify=true master-max=1
clone c_iscsi-scstd p_iscsi-scstd \
    meta interleave=true
clone c_p_iSCSITarget_tgt1 p_iSCSITarget_tgt1 \
    meta interleave=true
clone c_rbd_lun1 p_rbd_lun1 \
    meta interleave=true is-managed=true
location p_IP_tgt1-net10_sticks_on_node1 p_IP_tgt1-net10 -inf: node1
location p_IP_tgt2-net10_sticks_on_node2 p_IP_tgt2-net10 -inf: node2
colocation co_iSCSILun_lun1-follows-rbd inf: ms_iSCSILun_lun1 c_rbd_lun1
colocation co_iSCSILun_lun1-follows-tgts inf: ms_iSCSILun_lun1 c_p_iSCSITarget_tgt1
colocation co_p_IP_tgt1-net10-tgts inf: p_IP_tgt1-net10 c_p_iSCSITarget_tgt1
colocation co_p_IP_tgt2-net10-tgts inf: p_IP_tgt2-net10 c_p_iSCSITarget_tgt1
order o_c_iscsi-scstd-before-tgt1 0: c_iscsi-scstd c_p_iSCSITarget_tgt1
order o_p_IP_tgt1-net10-before-tgt 0: p_IP_tgt1-net10 c_p_iSCSITarget_tgt1
order o_p_IP_tgt2-net10-before-tgt 0: p_IP_tgt2-net10 c_p_iSCSITarget_tgt1
order o_rbd-before-iSCSILun_lun1 inf: c_rbd_lun1 ms_iSCSILun_lun1
order o_tgts-before-iSCSILun_lun1 inf: c_p_iSCSITarget_tgt1 ms_iSCSILun_lun1
```