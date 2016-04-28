vrrp_instance VI_1 {
    state MASTER
    interface eth0
    virtual_router_id 50
    priority 101
    advert_int 1
    virtual_ipaddress {
        172.17.9.250/24 dev eth0
    }
}

vrrp_instance VI_1 {
    state MASTER
    interface eth0
    virtual_router_id 50
    priority 100
    advert_int 1
    virtual_ipaddress {
        172.17.9.250/24 dev eth0
    }
}
