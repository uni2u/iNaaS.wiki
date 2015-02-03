# /wm/inaas/topology/json


***
GET


    "switchlist": [
        {
            "dpid": "00:00:00:02:c2:f8:e4:5a"
        },
        {
            "dpid": "00:00:00:02:c2:f8:00:00"
        },
        {
            "dpid": "00:00:4c:e6:76:c4:d8:1a"
        },
        {
            "dpid": "00:00:08:9e:01:a8:01:58"
        },
        {
            "dpid": "00:00:10:6f:3f:e7:bb:aa"
        },
        {
            "dpid": "00:c0:34:64:a9:5a:d5:c0"
        }
    ],
    "hostlist": [
        {
            "host_ip": "10.0.10.33",
            "host_name": "compute03",
            "mac": "00:0a:cd:25:c7:fb",
            "connected_sw": "00:00:4c:e6:76:c4:d8:1a",
            "connected_port": 3
        },
        {
            "host_ip": "10.0.10.31",
            "host_name": "compute01",
            "mac": "00:0a:cd:25:c7:f3",
            "connected_sw": "00:00:00:02:c2:f8:e4:5a",
            "connected_port": 2
        },
        {
            "host_ip": "10.0.10.32",
            "host_name": "compute02",
            "mac": "00:0a:cd:25:c7:e5",
            "connected_sw": "00:00:00:02:c2:f8:00:00",
            "connected_port": 2
        },
        {
            "host_ip": "10.0.10.21",
            "host_name": "networknode",
            "mac": "00:0a:cd:25:c6:69",
            "connected_sw": "00:00:10:6f:3f:e7:bb:aa",
            "connected_port": 1
        }
    ],
    "linklist": [
        {
            "src_sw": "00:00:10:6f:3f:e7:bb:aa",
            "src_port": 2,
            "dst_sw": "00:c0:34:64:a9:5a:d5:c0",
            "dst_port": 18
        },
        {
            "src_sw": "00:00:00:02:c2:f8:00:00",
            "src_port": 5,
            "dst_sw": "00:00:08:9e:01:a8:01:58",
            "dst_port": 13
        },
        {
            "src_sw": "00:c0:34:64:a9:5a:d5:c0",
            "src_port": 16,
            "dst_sw": "00:00:00:02:c2:f8:e4:5a",
            "dst_port": 3
        },
        {
            "src_sw": "00:c0:34:64:a9:5a:d5:c0",
            "src_port": 21,
            "dst_sw": "00:00:08:9e:01:a8:01:58",
            "dst_port": 47
        },
        {
            "src_sw": "00:00:00:02:c2:f8:00:00",
            "src_port": 1,
            "dst_sw": "00:c0:34:64:a9:5a:d5:c0",
            "dst_port": 15
        },
        {
            "src_sw": "00:00:08:9e:01:a8:01:58",
            "src_port": 13,
            "dst_sw": "00:00:00:02:c2:f8:00:00",
            "dst_port": 5
        },
        {
            "src_sw": "00:00:08:9e:01:a8:01:58",
            "src_port": 47,
            "dst_sw": "00:c0:34:64:a9:5a:d5:c0",
            "dst_port": 21
        },
        {
            "src_sw": "00:00:08:9e:01:a8:01:58",
            "src_port": 14,
            "dst_sw": "00:00:4c:e6:76:c4:d8:1a",
            "dst_port": 4
        },
        {
            "src_sw": "00:00:00:02:c2:f8:e4:5a",
            "src_port": 3,
            "dst_sw": "00:c0:34:64:a9:5a:d5:c0",
            "dst_port": 16
        },
        {
            "src_sw": "00:c0:34:64:a9:5a:d5:c0",
            "src_port": 17,
            "dst_sw": "00:00:4c:e6:76:c4:d8:1a",
            "dst_port": 1
        },
        {
            "src_sw": "00:00:4c:e6:76:c4:d8:1a",
            "src_port": 4,
            "dst_sw": "00:00:08:9e:01:a8:01:58",
            "dst_port": 14
        },
        {
            "src_sw": "00:c0:34:64:a9:5a:d5:c0",
            "src_port": 18,
            "dst_sw": "00:00:10:6f:3f:e7:bb:aa",
            "dst_port": 2
        },
        {
            "src_sw": "00:00:4c:e6:76:c4:d8:1a",
            "src_port": 1,
            "dst_sw": "00:c0:34:64:a9:5a:d5:c0",
            "dst_port": 17
        },
        {
            "src_sw": "00:00:08:9e:01:a8:01:58",
            "src_port": 11,
            "dst_sw": "00:00:10:6f:3f:e7:bb:aa",
            "dst_port": 4
        },
        {
            "src_sw": "00:00:08:9e:01:a8:01:58",
            "src_port": 12,
            "dst_sw": "00:00:00:02:c2:f8:e4:5a",
            "dst_port": 5
        },
        {
            "src_sw": "00:00:00:02:c2:f8:e4:5a",
            "src_port": 5,
            "dst_sw": "00:00:08:9e:01:a8:01:58",
            "dst_port": 12
        },
        {
            "src_sw": "00:c0:34:64:a9:5a:d5:c0",
            "src_port": 15,
            "dst_sw": "00:00:00:02:c2:f8:00:00",
            "dst_port": 1
        },
        {
            "src_sw": "00:00:10:6f:3f:e7:bb:aa",
            "src_port": 4,
            "dst_sw": "00:00:08:9e:01:a8:01:58",
            "dst_port": 11
        }
    ],
    "vmlist": [
        {
            "vm_id": "1e262d23-94b3-40ba-820e-6195559e1369",
            "connected_host": "compute02",
            "connected_mac": "00:0a:cd:25:c7:e5",
            "vnics": [
                {
                    "mac": "FA:16:3E:17:DD:18",
                    "vm_ip": "70.0.0.7",
                    "tenant_id": "34c0ae0cc37b43989a4ec654cfca5ccd",
                    "network_id": "48951b0c-e2e8-4961-82af-8ea1ebb219dc",
                    "subnet_id": "c5cbb237-a803-46ca-b51e-ca6e04219f4d",
                    "port_id": "3de9a799-0dee-4343-8e80-9cc9342c94a7"
                }
            ]
        },
        {
            "vm_id": "548e7ea2-86b9-49e0-83fa-6d3533267851",
            "connected_host": "compute01",
            "connected_mac": "00:0a:cd:25:c7:f3",
            "vnics": [
                {
                    "mac": "fa:16:3e:92:1f:c1",
                    "vm_ip": "70.0.0.5",
                    "tenant_id": "34c0ae0cc37b43989a4ec654cfca5ccd",
                    "network_id": "48951b0c-e2e8-4961-82af-8ea1ebb219dc",
                    "subnet_id": "c5cbb237-a803-46ca-b51e-ca6e04219f4d",
                    "port_id": "c3bfabf8-6d27-46a3-ae16-ba902c9feadb"
                }
            ]
        }
    ]
