
* /endpoints

	- Supported for Prometheus API
	- This endpoint lists all the PrometheusExporter scrape metrics endpoints that are supported.
	


## Prometheus API
 
	Example output:
	```console
    # curl https://9.XXX.XXX.46:9250/endpoints -k -u scale_admin:TXlWZXJ5U3Ryb25nUGFzc3cwcmQhCg==
	/metrics_gpfs_disk
	/metrics_gpfs_filesystem
	/metrics_gpfs_nsddisk
	/metrics_gpfs_nsdpool
	/metrics_gpfs_nsdfs
	/metrics_gpfs_poolio
	/metrics_gpfs_vfsx
	/metrics_gpfsioc
	/metrics_gpfs_vio64
	/metrics_gpfs_pddisk
	/metrics_gpfs_vflush
	/metrics_gpfs_node
	/metrics_gpfs_nodeapi
	/metrics_gpfs_filesystemapi
	/metrics_gpfs_lroc
	/metrics_gpfs_chms
	/metrics_gpfs_afm
	/metrics_gpfs_afmfs
	/metrics_gpfs_afmfset
	/metrics_gpfs_filesetquota
	/metrics_gpfs_fileset
	/metrics_gpfs_pool
	/metrics_gpfs_diskcap
	/metrics_gpfs_poolcap
	/metrics_gpfs_inodecap
	/metrics_gpfs_event_producer
	/metrics_gpfs_mmhealth
	/metrics_gpfs_mutex
	/metrics_gpfs_condvar
	/metrics_gpfs_qos
	/metrics_gpfs_fcm
	/metrics_gpfs_fcmda
	/metrics_gpfs_tscom
	/metrics_gpfs_hardware
	/metrics_nfsio
	/metrics_smb_stats
	/metrics_smb_globalstats
	/metrics_ctdb_stats
	/metrics_ctdb_dbstats
	
	```
