### Manual Provisioning a Jail

A jail can be manually provisioned by running the few commands at the bottom of each 

    export NEWJAIL=manuelo-jailo  (change this!)
    base_snapshot_exists || provision base
    create_staged_fs $NEWJAIL
    start_staged_jail $NEWJAIL
    jexec stage bash
    ... do a bunch of stuff inside the jail ...
    exit
    promote_staged_jail $NEWJAIL
