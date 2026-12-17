See https://prometheus.io/docs/instrumenting/writing_exporters/#port-numbers for why this exists. Integrations other than exporters (e.g. adapters, webhooks) may also be listed here.

**Please look for open ports on this list (Ctrl+F "FREE") before adding a new port. Thanks!**

If you do not have a public repository with working code or you do not intend to immediately begin work on a project, please do not allocate a port.

## Core components starting at 9090

| Port | Protocol | Component |
| ---- | -------- | --------- |
| 9090 | http | Prometheus server |
| 9091 | http | Pushgateway |
| 9092 | n/a | UNALLOCATED (to avoid collision with Kafka) |
| 9093 | http | Alertmanager |
| 9094 | ? | Alertmanager clustering |

## Exporters starting at 9100

| Port | Exporter |
| ---- | -------- |
| 9100 | [Node exporter](http://github.com/prometheus/node_exporter) |
| 9101 | [HAProxy exporter](http://github.com/prometheus/haproxy_exporter) (v2 has [native](https://github.com/prometheus/haproxy_exporter#official-prometheus-exporter) support) |
| 9102 | [StatsD exporter](http://github.com/prometheus/statsd_exporter): Metrics |
| 9103 | [Collectd exporter](http://github.com/prometheus/collectd_exporter) |
| 9104 | [MySQLd exporter](http://github.com/prometheus/mysqld_exporter) |
| 9105 | [Mesos exporter](http://github.com/mesosphere/mesos_exporter) |
| 9106 | [CloudWatch exporter](https://github.com/prometheus/cloudwatch_exporter) |
| 9107 | [Consul exporter](http://github.com/prometheus/consul_exporter) |
| 9108 | [Graphite exporter](http://github.com/prometheus/graphite_exporter): Metrics |
| 9109 | [Graphite exporter](http://github.com/prometheus/graphite_exporter): Ingestion |
| 9110 | [Blackbox exporter](https://github.com/prometheus/blackbox_exporter) |
| 9111 | [Expvar exporter](/docker-infra/expvar_exporter) |
| 9112 | [promacct: pcap-based network traffic accounting](https://github.com/kumina/promacct) |
| 9113 | [Nginx exporter](/discordianfish/nginx_exporter) [[alternative](/nginxinc/nginx-prometheus-exporter)] |
| 9114 | [Elasticsearch exporter](https://github.com/justwatchcom/elasticsearch_exporter) |
| 9115 | [Blackbox exporter](http://github.com/prometheus/blackbox_exporter) |
| 9116 | [SNMP exporter](http://github.com/prometheus/snmp_exporter) |
| 9117 | [Apache exporter](https://github.com/Lusitaniae/apache_exporter) |
| 9118 | [Jenkins exporter](https://github.com/RobustPerception/python_examples/tree/master/jenkins_exporter) |
| 9119 | [BIND exporter](https://github.com/digitalocean/bind_exporter) |
| 9120 | [PowerDNS exporter](https://github.com/janeczku/powerdns_exporter) |
| 9121 | [Redis exporter](https://github.com/oliver006/redis_exporter) |
| 9122 | [InfluxDB exporter](https://github.com/prometheus/influxdb_exporter) |
| 9123 | [RethinkDB exporter](https://github.com/oliver006/rethinkdb_exporter) |
| 9124 | [FreeBSD sysctl exporter](https://github.com/freebsd/freebsd-src/tree/main/usr.sbin/prometheus_sysctl_exporter) ([documentation](https://www.freebsd.org/cgi/man.cgi?query=prometheus_sysctl_exporter)) |
| 9125 | [StatsD exporter](http://github.com/prometheus/statsd_exporter): Ingestion |
| 9126 | [New Relic exporter](https://github.com/jfindley/newrelic_exporter) |
| 9126 | [Dynatrace Exporter](https://github.com/Apside-TOP/dynatrace_exporter) |
| 9127 | [PgBouncer exporter](http://git.cbaines.net/prometheus-pgbouncer-exporter/) |
| 9128 | [Ceph exporter](https://github.com/digitalocean/ceph_exporter/) |
| 9129 | [HAProxy Log exporter](http://git.cbaines.net/prometheus-haproxy-log-exporter/) |
| 9130 | [UniFi Poller](https://github.com/unifi-poller/unifi-poller) and [UniFi exporter (archived, use UniFi Poller or SNMP instead)](https://github.com/mdlayher/unifi_exporter) |
| 9131 | [Varnish exporter](https://github.com/jonnenauha/prometheus_varnish_exporter) |
| 9132 | [Airflow exporter](https://github.com/shalb/airflow-exporter) |
| 9133 | [Fritz!Box exporter](https://github.com/ndecker/fritzbox_exporter) |
| 9134 | [ZFS exporter](https://github.com/eliothedeman/zfs_exporter) / [ZFS exporter (pdf)](https://github.com/pdf/zfs_exporter) |
| 9135 | [rTorrent exporter](https://github.com/mdlayher/rtorrent_exporter) |
| 9136 | [Collins exporter](https://github.com/soundcloud/collins_exporter) |
| 9137 | [SiliconDust HDHomeRun exporter](https://github.com/mdlayher/hdhomerun_exporter) |
| 9138 | [Heka exporter](https://github.com/imgix/heka_exporter) |
| 9139 | [Azure SQL exporter](https://github.com/iamseth/azure_sql_exporter) |
| 9140 | [Mirth exporter](https://github.com/vynca/mirth_exporter) |
| 9141 | [Zookeeper exporter](https://github.com/carlpett/zookeeper_exporter) |
| 9141 | [Ping Exporter](https://github.com/wbollock/ping_exporter) |
| 9142 | [BIG-IP exporter](https://github.com/ExpressenAB/bigip_exporter) |
| 9142 | [BIG-IP Exporter](https://github.com/txst-sysops/prometheus-exporter-bigip) (forked, WIP) |
| 9143 | [Cloudmonitor exporter](https://github.com/ExpressenAB/cloudmonitor_exporter) |
| 9144 | [grok_exporter](https://github.com/fstab/grok_exporter) |
| 9145 | [Aerospike exporter](https://github.com/alicebob/asprom) |
| 9146 | [Icecast exporter](https://github.com/markuslindenberg/icecast_exporter) |
| 9147 | [Nginx Request exporter](https://github.com/markuslindenberg/nginx_request_exporter) |
| 9148 | [NATS exporter](https://github.com/markuslindenberg/nats_exporter) |
| 9149 | [Passenger exporter](https://github.com/stuartnelson3/passenger_exporter) |
| 9150 | [Memcached exporter](https://github.com/prometheus/memcached_exporter) |
| 9151 | [Varnish Request exporter](https://github.com/stigsb/varnish_request_exporter) |
| 9152 | [Command runner exporter](https://github.com/tomwilkie/prom-run) |
| 9153 | [CoreDNS](https://coredns.io/plugins/metrics/) |
| 9154 | [Postfix Exporter](https://github.com/kumina/postfix_exporter) |
| 9155 | [vSphere Graphite](https://github.com/cblomart/vsphere-graphite) |
| 9156 | [WebDriver Exporter](https://github.com/mattbostock/webdriver_exporter) |
| 9157 | [IBM MQ exporter](https://github.com/ibm-messaging/mq-golang) |
| 9158 | [Pingdom Exporter](https://github.com/strike-team/pingdom_exporter) |
| 9159 | [Syslogstash](https://github.com/discourse/syslogstash) metrics |
| 9160 | [Apache Flink Exporter](https://github.com/matsumana/flink_exporter) |
| 9161 | [Oracle DB Exporter](https://github.com/iamseth/oracledb_exporter) |
| 9162 | [apcupsd exporter](https://github.com/mdlayher/apcupsd_exporter) |
| 9163 | [zgres exporter](https://github.com/jinty/zgres/blob/master/zgres/prometheus.py) |
| 9164 | [s6_exporter](https://github.com/imgix/s6_exporter) |
| 9165 | [AWS instance health exporter](https://github.com/bobtfish/aws-instance-health-exporter)
| 9165 | [Keepalived Exporter](https://github.com/cafebazaar/keepalived-exporter) |
| 9166 | [Dovecot exporter](https://github.com/kumina/dovecot_exporter) |
| 9167 | [Unbound exporter](https://github.com/kumina/unbound_exporter) |
| 9168 | [gitlab-monitor](https://gitlab.com/gitlab-org/gitlab-monitor/) |
| 9169 | [Lustre exporter](https://github.com/HewlettPackard/lustre_exporter) |
| 9170 | [Docker Hub Exporter](https://github.com/infinityworksltd/docker-hub-exporter) |
| 9171 | [GitHub Exporter](https://github.com/githubexporter/github-exporter) [[alternative](https://github.com/jkroepke/github_exporter)] |
| 9172 | [Script Exporter](https://github.com/adhocteam/script_exporter) |
| 9173 | [Rancher Exporter](https://github.com/infinityworksltd/prometheus-rancher-exporter) |
| 9174 | [Docker-Cloud Exporter](https://github.com/infinityworksltd/docker-cloud-exporter) |
| 9175 | [Saltstack exporter](https://github.com/BonnierNews/saltstack_exporter) |
| 9176 | [OpenVPN exporter](https://github.com/kumina/openvpn_exporter) |
| 9177 | [libvirt exporter](https://github.com/kumina/libvirt_exporter) |
| 9178 | [Stream exporter](https://github.com/carlpett/stream_exporter) |
| 9179 | [Shield exporter](https://github.com/bosh-prometheus/shield_exporter) |
| 9180 | [ScyllaDB exporter](https://github.com/scylladb/scylla) |
| 9181 | [Openstack Ceilometer exporter](https://github.com/carlpett/openstack-ceilometer_exporter) |
| 9182 | [Windows exporter](https://github.com/prometheus-community/windows_exporter/) _(Formerly wmi_exporter)_ |
| 9183 | [Openstack exporter](https://github.com/CanonicalLtd/prometheus-openstack-exporter) |
| 9184 | [Twitch exporter](https://github.com/damoun/twitch_exporter) |
| 9185 | [Kafka topic exporter](https://github.com/ogibayashi/kafka-topic-exporter) |
| 9186 | [Cloud Foundry Firehose exporter](https://github.com/bosh-prometheus/firehose_exporter) |
| 9187 | [PostgreSQL exporter](https://github.com/wrouesnel/postgres_exporter) |
| 9188 | [Crypto exporter](https://github.com/ix-ai/crypto-exporter) |
| 9189 | [Hetzner Cloud CSI Driver (Nodes)](https://github.com/hetznercloud/csi-driver) |
| 9190 | [BOSH exporter](https://github.com/bosh-prometheus/bosh_exporter) |
| 9191 | [netflow exporter](https://github.com/paihu/netflow_exporter) |
| 9192 | [ceph_exporter](https://github.com/jcollie/ceph_exporter) |
| 9193 | [Cloud Foundry exporter](https://github.com/bosh-prometheus/cf_exporter) |
| 9194 | [BOSH TSDB exporter](https://github.com/bosh-prometheus/bosh_tsdb_exporter) |
| 9195 | [MaxScale exporter](https://github.com/skord/maxscale_exporter) |
| 9196 | [UPnP Internet Gateway Device exporter](https://github.com/yrro/igd-exporter) |
| 9197 | [Google's mtail log data extractor](https://github.com/google/mtail) |
| 9198 | [Logstash exporter](https://github.com/BonnierNews/logstash_exporter) |
| 9199 | [Cloudflare exporter](https://github.com/wehkamp/docker-prometheus-cloudflare-exporter) |
| 9200 | UNALLOCATED (to avoid collision with Elasticsearch) |
| 9201 | Remote storage bridge example code |
| 9202 | [Pacemaker exporter](https://github.com/marcan/pacemaker-exporter) |
| 9203 | [Domain Exporter](https://github.com/shift/domain_exporter) |
| 9204 | [PCSensor TEMPer exporter](https://github.com/yrro/temper-exporter) |
| 9205 | [Nextcloud exporter](https://github.com/xperimental/nextcloud-exporter) |
| 9206 | [Elasticsearch exporter](https://github.com/braedon/prometheus-es-exporter) (queries and cluster metrics) |
| 9207 | [MySQL exporter](https://github.com/braedon/prometheus-mysql-exporter) (queries) |
| 9208 | [Kafka Consumer Group exporter](https://github.com/braedon/prometheus-kafka-consumer-group-exporter) |
| 9209 | [FastNetMon Advanced exporter](https://fastnetmon.com/docs-fnm-advanced/) |
| 9210 | [Netatmo exporter](https://github.com/xperimental/netatmo-exporter) |
| 9211 | [dnsbl-exporter](https://github.com/Luzilla/dnsbl_exporter/) |
| 9212 | [DigitalOcean Exporter](https://github.com/metalmatze/digitalocean_exporter) |
| 9213 | [Custom Exporter](https://github.com/orange-cloudfoundry/custom_exporter) |
| 9214 | [MQTT Blackbox Exporter](https://github.com/inovex/mqtt_blackbox_exporter) |
| 9215 | [Prometheus Graphite Bridge](https://github.com/stuart-c/prometheus-graphite-bridge) |
| 9216 | [MongoDB Exporter](https://github.com/percona/mongodb_exporter) |
| 9217 | [Consul agent exporter](https://github.com/BonnierNews/consul-agent_exporter) |
| 9218 | [promql-guard](https://github.com/kfdm/promql-guard) |
| 9219 | [SSL Certificate exporter](https://github.com/ribbybibby/ssl_exporter) |
| 9220 | [NetApp Trident exporter](https://github.com/NetApp/trident) |
| 9221 | [Proxmox VE Exporter](https://github.com/prometheus-pve/prometheus-pve-exporter) |
| 9222 | [AWS ECS exporter](https://github.com/slok/ecs-exporter) |
| 9223 | [BladePSGI exporter](https://github.com/johto/BladePSGI_exporter) |
| 9224 | [fluentd exporter](https://github.com/wyukawa/fluentd_exporter) |
| 9225 | [mailexporter](https://github.com/cherti/mailexporter) |
| 9226 | [allas](https://github.com/johto/allas) |
| 9227 | [proc_exporter](https://github.com/arnarg/proc_exporter) |
| 9228 | [Flussonic exporter](https://github.com/vsperson/flussonic-exporter) |
| 9229 | [gitlab-workhorse](https://gitlab.com/gitlab-org/gitlab-workhorse) |
| 9230 | [Network UPS Tools exporter](https://github.com/dominikh/go-nut/tree/master/cmd/nut_exporter) |
| 9231 | [Solr exporter](https://github.com/noony/prometheus-solr-exporter) |
| 9232 | [Osquery exporter](https://github.com/zwopir/osquery_exporter) |
| 9233 | [mgmt exporter](https://github.com/purpleidea/mgmt) |
| 9234 | [mosquitto exporter](https://github.com/sapcc/mosquitto-exporter) |
| 9235 | [gitlab-pages exporter](https://gitlab.com/gitlab-org/gitlab-pages/) |
| 9236 | [gitlab gitaly exporter](https://gitlab.com/gitlab-org/gitaly) |
| 9237 | [SQL Exporter](https://github.com/justwatchcom/sql_exporter) |
| 9238 | [uWSGI Exporter](https://github.com/AndreaGreco/prometeus_uwsgi_exporter) [[alternative](https://github.com/timonwong/uwsgi_exporter)] |
| 9239 | [Surfboard Exporter](https://github.com/ipstatic/surfboard_exporter) |
| 9240 | [Tinyproxy exporter](https://github.com/igzivkov/tinyproxy_exporter) |
| 9241 | [ArangoDB Exporter](https://gitlab.com/flare/arangodb-exporter) |
| 9242 | [Ceph RADOSGW Usage Exporter](https://github.com/blemmenes/radosgw_usage_exporter) |
| 9243 | [Chef Compliance exporter](https://github.com/contino/chef_compliance_exporter) |
| 9244 | [Moby Container Exporter](https://github.com/infinityworks/moby-container-stats) |
| 9245 | [Naemon / Nagios Exporter](https://github.com/Griesbacher/Iapetos) |
| 9246 | [SmartPi](https://github.com/nDenerserve/SmartPi) |
| 9247 | [Sphinx Exporter](https://github.com/foxdalas/sphinx_exporter) |
| 9248 | [FreeBSD gstat Exporter](https://github.com/tykling/gstat_exporter) |
| 9249 | [Apache Flink Metrics Reporter](https://ci.apache.org/projects/flink/flink-docs-master/monitoring/metrics.html#prometheus-orgapacheflinkmetricsprometheusprometheusreporter) |
| 9250 | [OpenTSDB Exporter](https://github.com/cloudflare/opentsdb_exporter) |
| 9251 | [Sensu Exporter](https://github.com/reachlin/sensu_exporter) |
| 9252 | [GitLab Runner Exporter](https://gitlab.com/gitlab-org/gitlab-ci-multi-runner) |
| 9253 | [PHP-FPM exporter](https://github.com/JamesBarwell/phpfpm_exporter) [[alternative](https://github.com/kumina/phpfpm_exporter)] [[alternative](https://github.com/hipages/php-fpm_exporter)] [[alternative (for k8s envs)](https://github.com/oleh-ozimok/php-fpm-exporter)] |
| 9254 | [Kafka Burrow exporter](https://github.com/jirwin/burrow_exporter) |
| 9255 | [Google Stackdriver exporter](https://github.com/frodenas/stackdriver_exporter) |
| 9256 | [Process exporter](https://github.com/ncabatoff/process-exporter) / [td-agent exporter](https://github.com/matsumana/td-agent_exporter) |
| 9257 | [S.M.A.R.T. exporter](https://github.com/cloudandheat/prometheus_smart_exporter) |
| 9258 | [Hello Sense Exporter](https://github.com/xperimental/hello-exporter) |
| 9259 | [Azure Resources Exporter](https://github.com/FXinnovation/azure-resources-exporter) |
| 9260 | [Buildkite Exporter](https://github.com/smithamax/buildkite_exporter) |
| 9261 | [Grafana exporter](https://github.com/frodenas/grafana_exporter) |
| 9262 | [Bloomsky exporter](https://github.com/krazylek/bloomsky-prometheus-exporter) |
| 9263 | [VMWare Guest exporter](https://github.com/ncabatoff/vmwareguest-exporter) |
| 9264 | [Nest exporter](https://github.com/jcollie/nest_exporter) |
| 9265 | [Weather exporter](https://github.com/gca3020/weather_exporter) |
| 9266 | [OpenHAB exporter](https://github.com/jcollie/openhab_exporter) |
| 9267 | [Nagios Livestatus Exporter](https://github.com/m-lab/prometheus-nagios-exporter) |
| 9268 | [CrateDB remote remote read/write adapter](https://github.com/crate/crate_adapter) |
| 9269 | [fluent-agent-lite exporter](https://github.com/matsumana/fluent-agent-lite_exporter) |
| 9270 | [Jmeter exporter](https://github.com/johrstrom/jmeter-prometheus-plugin) |
| 9271 | [Pagespeed exporter](https://github.com/foomo/pagespeed_exporter) |
| 9272 | [VMWare exporter](https://github.com/pryorda/vmware_exporter) |
| 9273 | [Telegraf prometheus_client](https://github.com/influxdata/telegraf) |
| 9274 | [Kubernetes PersistentVolume Disk Usage Exporter](https://github.com/joar/k8s-pv-disk-usage-exporter) |
| 9275 | [NRPE exporter](https://github.com/robustperception/nrpe_exporter) |
| 9276 | [GitHubQL Exporter](https://github.com/metalmatze/githubql_exporter)
| 9276 | [Azure Monitor exporter](https://github.com/RobustPerception/azure_metrics_exporter) |
| 9277 | [Mongo collection exporter](https://github.com/y8/mongo_collection_exporter) |
| 9278 | [Crypto Miner exporter](https://github.com/bugroger/miner-exporter) |
| 9279 | [InstaClustr Exporter](https://github.com/fcgravalos/instaclustr_exporter) |
| 9280 | [Citrix NetScaler Exporter](https://github.com/rokett/Citrix-NetScaler-Exporter) |
| 9281 | [Fastd Exporter](https://github.com/freifunk-darmstadt/fastd-exporter) |
| 9282 | [FreeSWITCH Exporter](https://github.com/moises-silva/mod_prometheus) (Rust) - [[alternative in Go](https://github.com/florentchauveau/freeswitch_exporter)] |
| 9283 | [Ceph ceph-mgr "prometheus" plugin](https://github.com/ceph/ceph) |
| 9284 | [Gobetween](https://github.com/yyyar/gobetween) |
| 9285 | [Database exporter](https://github.com/Corundex/database_exporter) (oracle/postgres/mssql/mysql sql queries) |
| 9286 | [VDO Compression and deduplication exporter](https://github.com/pcuzner/vdo_exporter) |
| 9287 | [Ceph iSCSI Gateway Statistics](https://github.com/ceph/ceph-iscsi) |
| 9288 | [Elgato Key Light exporter](https://github.com/mdlayher/keylight_exporter)
| 9288 | [consrv](https://github.com/mdlayher/consrv) |
| 9289 | [Lovoo's IPMI Exporter](https://github.com/lovoo/ipmi_exporter) (to be run on the IPMI host itself) |
| 9290 | [SoundCloud's IPMI Exporter](https://github.com/soundcloud/ipmi_exporter) (querying IPMI externally, blackbox-exporter style) |
| 9291 | [IBM Z HMC Exporter](https://github.com/zhmcclient/zhmc-prometheus-exporter) |
| 9292 | [Netapp ONTAP API Exporter](https://github.com/sapcc/netapp-api-exporter) |
| 9293 | [Connection Status Exporter](https://github.com/daviddetorres/connection-status-exporter) |
| 9294 | [MiFlora / Flower Care Exporter](https://github.com/xperimental/flowercare-exporter) |
| 9295 | [Freifunk Exporter](https://github.com/xperimental/freifunk-exporter) |
| 9296 | [ODBC Exporter](https://github.com/MACHBASE/prometheus-odbc-exporter) |
| 9297 | [Machbase Exporter](https://github.com/MACHBASE/prometheus-machbase-exporter) |
| 9298 | [Generic Exporter](https://github.com/klau2005/prometheus_generic_exporter) |
| 9299 | [Exporter Aggregator](https://github.com/tynany/exporter_aggregator) |
| 9300 | UNALLOCATED (to avoid collision with Elasticsearch) |
| 9301 | [Squid Exporter](https://github.com/boynux/squid-exporter) |
| 9302 | [Faucet SDN Faucet Exporter](https://github.com/REANNZ/faucet/) |
| 9303 | [Faucet SDN Gauge Exporter](https://github.com/REANNZ/faucet/) |
| 9304 | [Logstash Exporter](https://gitlab.com/alxrem/prometheus-logstash-exporter/) |
| 9305 | [go-ethereum Exporter](https://gitlab.com/tlex/geth-exporter/) |
| 9306 | [Kyototycoon Exporter](https://github.com/kanga333/kyototycoon_exporter/) |
| 9307 | [Audisto exporter](https://github.com/ZeitOnline/audisto_exporter) |
| 9308 | [Kafka Exporter](https://github.com/danielqsj/kafka_exporter/) |
| 9309 | [Fluentd Exporter](https://github.com/V3ckt0r/fluentd_exporter) |
| 9310 | [Open vSwitch Exporter](https://github.com/digitalocean/openvswitch_exporter) |
| 9311 | [IOTA Exporter](https://github.com/crholliday/iota-prom-exporter) |
| 9312 | UNALLOCATED (to avoid collision with Sphinx search API) |
| 9313 | [Cloudprober Exporter](https://github.com/google/cloudprober) |
| 9314 | [eris Exporter](https://github.com/prologic/eris) |
| 9315 | [Centrifugo Exporter](https://github.com/nordicdyno/centrifugo_exporter) |
| 9316 | [Tado Exporter](https://github.com/exporters/tado) |
| 9317 | [Tellstick Local Exporter](https://github.com/hoihrig/prometheus-tellstick-exporter) |
| 9318 | [conntrack Exporter](https://github.com/hiveco/conntrack_exporter) |
| 9319 | [FLEXlm Exporter](https://github.com/mjtrangoni/flexlm_exporter) |
| 9320 | [Consul Telemetry Exporter](https://github.com/SWCE/consul_telemetry_exporter) |
| 9321 | [Spring Boot Actuator Exporter](https://github.com/Scalify/spring_exporter) |
| 9322 | [haproxy_abuser_exporter](https://github.com/Bigpoint/haproxy_abuser_exporter) |
| 9323 | [Docker Prometheus Metrics](https://github.com/docker/docker) under `/metrics` endpoint |
| 9324 | [Bird Routing Daemon Exporter](https://github.com/czerwonk/bird_exporter) |
| 9325 | [oVirt Exporter](https://github.com/czerwonk/ovirt_exporter) |
| 9326 | [JunOS Exporter](https://github.com/czerwonk/junos_exporter) [[alternative](https://github.com/minefuto/junos-exporter)] |
| 9327 | [S3 Exporter](https://github.com/jamotion/s3-exporter) |
| 9328 | [OpenLDAP syncrepl Exporter](https://github.com/ThoreKr/syncrepl_exporter) |
| 9329 | [CUPS Exporter](https://github.com/ThoreKr/cups_exporter) |
| 9330 | [OpenLDAP Metrics Exporter](https://github.com/tomcz/openldap_exporter) |
| 9331 | [influx-spout Prometheus Metrics](https://github.com/jumptrading/influx-spout/) |
| 9332 | [Network Exporter](https://github.com/Selfnet/prometheus-network-exporter) |
| 9333 | [Vault PKI Exporter](https://github.com/aarnaud/vault-pki-exporter) |
| 9334 | [Ejabberd exporter ](https://github.com/greizgh/ejabberd_exporter) |
| 9335 | [nexsan exporter](https://github.com/yrro/nexsan-exporter) |
| 9336 | [Mediacom Internet Usage Exporter](https://github.com/jcollie/mediacom-internet-usage-exporter) |
| 9337 | [mqttgateway](https://github.com/inuits/mqttgateway) |
| 9338 | [cAdvisor (Container Advisor) alternate port](https://github.com/google/cadvisor) |
| 9339 | [GameDig](https://github.com/Riley19280/gamedig-exporter) |
| 9340 | [S3 Exporter](https://github.com/hnln-dev/s3-exporter) [[alternative](https://github.com/ribbybibby/s3_exporter)]
| 9341 | [slurm exporter](https://github.com/SckyzO/slurm_exporter) |
| 9342 | [FRR Exporter](https://github.com/tynany/frr_exporter) |
| 9343 | [GridServer Exporter](https://github.com/mhale/gridserver-exporter) |
| 9344 | [MQTT Exporter](https://github.com/bendikwa/mqtt_exporter) |
| 9345 | [Ruckus SmartZone Exporter](https://github.com/ddericco/smartzone_exporter) |
| 9346 | [Ping Exporter](https://github.com/knsd/ping-exporter) |
| 9347 | [Junos Exporter](https://github.com/tynany/junos_exporter) |
| 9348 | [BigQuery Exporter](https://github.com/m-lab/prometheus-bigquery-exporter) |
| 9349 | [Configurable Elasticsearch query exporter](https://github.com/croesnick/promesque) |
| 9350 | [ThousandEyes Exporter](https://github.com/sapcc/1000eyes_exporter) |
| 9351 | [Wal-e/wal-g exporter](https://github.com/camptocamp/wal-g-prometheus-exporter) |
| 9352 | [Nature Remo Exporter](https://github.com/kenfdev/remo-exporter) |
| 9353 | [Ceph Exporter](https://github.com/vinted/ceph-exporter) |
| 9354 | [Deluge Exporter](https://github.com/tobbez/deluge_exporter) |
| 9355 | [Nightwatch.js Exporter](https://github.com/nmcclain/nightwatchjs_exporter) / [Redis Sentinel Exporter](https://github.com/leominov/redis_sentinel_exporter) |
| 9356 | [Pacemaker Exporter](https://github.com/mjtrangoni/pacemaker_exporter) |
| 9357 | [P1 Exporter](https://github.com/rgruyters/prometheus-p1-exporter) |
| 9358 | [Performance Counters Exporter](https://github.com/rgl/PerformanceCountersExporter) |
| 9359 | [Sidekiq Prometheus](https://github.com/fastly/sidekiq-prometheus) |
| 9360 | [PowerShell Exporter](https://github.com/rgl/PowerShellExporter) |
| 9361 | [Scaleway SD Exporter](https://github.com/scaleway/prometheus-scw-sd) |
| 9362 | [Cisco Exporter](https://github.com/lwlcom/cisco_exporter) |
| 9363 | [ClickHouse](https://github.com/ClickHouse/ClickHouse) |
| 9364 | [Continent8 Exporter](https://github.com/shift/continent8_exporter) |
| 9365 | [Cumulus Linux Exporter](https://github.com/tynany/cumulus_exporter) |
| 9366 | [HAProxy Stick Table Exporter](https://github.com/sportradar/HAProxy-stick-tables-exporter) |
| 9367 | [teamspeak3_exporter](https://gitea.lubiland.de/lub/teamspeak3_exporter) |
| 9368 | [Ethereum Client Exporter](https://github.com/31z4/ethereum-prometheus-exporter) |
| 9369 | [Prometheus PushProx](https://github.com/RobustPerception/PushProx) |
| 9370 | [u-bmc](https://github.com/u-root/u-bmc) |
| 9371 | [conntrack-stats-exporter](https://github.com/jwkohnen/conntrack-stats-exporter) |
| 9372 | [AppMetrics/Prometheus](https://github.com/AppMetrics/AppMetrics) |
| 9373 | [GCP Service Discovery](https://github.com/m-lab/gcp-service-discovery) |
| 9374 | ["Smokeping" prober"](https://github.com/SuperQ/smokeping_exporter) |
| 9375 | [Particle Exporter](https://github.com/DazWilkin/particle-exporter) |
| 9376 | [falco-exporter](https://github.com/falcosecurity/falco-exporter) (deprecated) |
| 9377 | [Cisco ACI Exporter](https://github.com/RavuAlHemio/prometheus_aci_exporter) |
| 9378 | [etcd gRPC Proxy Exporter](https://github.com/coreos/etcd) |
| 9379 | [etcd Exporter](https://github.com/coreos/etcd) |
| 9380 | [MythTV Exporter](https://github.com/thknepper/mythtv_exporter) |
| 9381 | [Kafka ZooKeeper Exporter](https://github.com/cloudflare/kafka_zookeeper_exporter) |
| 9382 | [FRRouting Exporter ](https://github.com/snapserv/prometheus-frr-exporter) |
| 9383 | [AWS Health Exporter](https://github.com/Jimdo/aws-health-exporter) |
| 9384 | [AWS SQS Exporter](https://github.com/jmal98/sqs_exporter) |
| 9385 | [apcupsdexporter](https://github.com/tynsh/apcupsdexporter) |
| 9386 | [httpd-exporter](https://github.com/technicalguru/httpd-exporter)
| 9386 | [Tankerkönig API Exporter](https://github.com/lukasmalkmus/tankerkoenig_exporter) |
| 9387 | [SABnzbd Exporter](https://github.com/msroest/sabnzbd_exporter) |
| 9388 | [Linode Exporter](https://github.com/DazWilkin/linode-exporter) |
| 9389 | [Scylla-Cluster-Tests Exporter](https://github.com/scylladb/scylla-cluster-tests/) |
| 9390 | [Kannel Exporter](https://github.com/apostvav/kannel_exporter) |
| 9391 | [Concourse Prometheus Metrics](https://concourse.ci/metrics.html) |
| 9392 | [Generic Command Line Output Exporter](https://github.com/MarioMartReq/generic-exporter) |
| 9393 | [Patroni Exporter](https://github.com/ccakes/patroni_exporter)
| 9393 | [Alertmanager Github Webhook Receiver](https://github.com/m-lab/alertmanager-github-receiver) |
| 9394 | [Ruby Prometheus Exporter](https://github.com/discourse/prometheus_exporter) |
| 9395 | [LDAP Exporter](https://github.com/titisan/ldap_exporter) |
| 9396 | [Monerod Exporter](https://github.com/ExcitableAardvark/monerod_exporter) |
| 9397 | [COMAP](https://gitlab.com/sre-gems/comap) |
| 9398 | [Open Hardware Monitor Exporter](https://github.com/rgl/OpenHardwareMonitorExporter) |
| 9399 | [Prometheus SQL Exporter](https://github.com/free/sql_exporter) |
| 9400 | [RIPE Atlas Exporter](https://github.com/czerwonk/atlas_exporter) |
| 9400 | [Prometheus TWCli Exporter](https://github.com/pritpal-sabharwal/prometheus-twcli-exporter) |
| 9401 | [1-Wire Exporter](https://github.com/bugroger/onewire-exporter) |
| 9402 | [Google Cloud Platform Exporter](https://github.com/DazWilkin/gcp-exporter) |
| 9403 | [Zerto Exporter](https://github.com/claranet/zerto-exporter) |
| 9404 | [JMX Exporter](https://github.com/prometheus/jmx_exporter) |
| 9405 | [Discourse Exporter](https://github.com/discourse/discourse-prometheus) |
| 9406 | [HHVM Exporter](https://github.com/wikimedia/operations-software-hhvm_exporter) |
| 9407 | [OBS Studio Exporter](https://github.com/lukegb/obs_studio_exporter) |
| 9408 | [RDS Enhanced Monitoring Exporter](https://github.com/mtanda/rds_enhanced_monitoring_exporter) |
| 9409 | [ovn-kubernetes Master Exporter](https://github.com/ovn-org/ovn-kubernetes) |
| 9410 | [ovn-kubernetes Node Exporter](https://github.com/ovn-org/ovn-kubernetes) |
| 9411 | [SoftEther Exporter](https://github.com/dalance/softether_exporter) |
| 9412 | [Sentry Exporter](https://github.com/snakecharmer/sentry_exporter) |
| 9413 | [MogileFS Exporter](https://github.com/KKBOX/mogilefs-exporter) |
| 9414 | [Homey Exporter](https://github.com/rickardp/homey-prometheus-exporter) |
| 9415 | [cloudwatch_read_adapter](https://github.com/mtanda/cloudwatch_read_adapter) |
| 9416 | [HP iLO Metrics Exporter](https://github.com/hpilo-exporter/hpilo-exporter) |
| 9417 | [Ethtool Exporter](https://github.com/adeverteuil/ethtool_exporter) |
| 9418 | [Gearman Exporter](https://github.com/bakins/gearman-exporter) |
| 9419 | [RabbitMQ Exporter](https://github.com/kbudde/rabbitmq_exporter) |
| 9420 | [Couchbase Exporter](https://github.com/brunopsoares/prometheus_couchbase_exporter) |
| 9421 | [APIcast](https://github.com/3scale/apicast) |
| 9422 | [jolokia_exporter](https://github.com/scalify/jolokia_exporter) |
| 9423 | [HP RAID Exporter](https://github.com/ProdriveTechnologies/hpraid_exporter), [prometheus-smartraid-exporter](https://gitlab.com/calestyo/prometheus-smartraid-exporter) |
| 9424 | [InfluxDB Stats Exporter](https://github.com/carlpett/influxdb_stats_exporter) |
| 9425 | [Pachyderm Exporter](https://github.com/button/pachyderm_exporter) |
| 9426 | [Vespa engine exporter](https://github.com/vespa-engine/vespa_exporter) |
| 9427 | [Ping Exporter](https://github.com/czerwonk/ping_exporter) |
| 9428 | [SSH Exporter](https://github.com/Nordstrom/ssh_exporter) |
| 9429 | [Uptimerobot Exporter](https://github.com/wosc/prometheus-uptimerobot) |
| 9430 | [CoreRAD](https://github.com/mdlayher/corerad) |
| 9431 | [Hpfeeds broker Exporter](https://github.com/Jc2k/hpfeeds3) |
| 9432 | [Windows perflib exporter](https://github.com/leoluk/perflib_exporter) |
| 9433 | [Knot exporter](https://github.com/ghedo/knot_exporter) |
| 9434 | [OpenSIPS exporter](https://github.com/VoIPGRID/opensips_exporter) |
| 9435 | [eBPF exporter](https://github.com/cloudflare/ebpf_exporter) |
| 9436 | [nshttpd/mikrotik-exporter](https://github.com/nshttpd/mikrotik-exporter), [swoga/mikrotik-exporter](https://github.com/swoga/mikrotik-exporter) |
| 9437 | [Dell EMC Isilon Exporter](https://github.com/paychex/prometheus-isilon-exporter) |
| 9438 | [Dell EMC ECS Exporter](https://github.com/paychex/prometheus-emcecs-exporter) |
| 9439 | [Bitcoind exporter](https://github.com/LePetitBloc/bitcoind-exporter) |
| 9440 | [RavenDB Exporter](https://github.com/marcinbudny/ravendb_exporter) |
| 9441 | [Nomad Exporter](https://github.com/pcarranza/nomad-exporter) |
| 9442 | [Mcrouter Exporter](https://github.com/Dev25/mcrouter_exporter) |
| 9443 | [Napalm Logs Exporter](https://github.com/napalm-automation/napalm-logs) |
| 9444 | [FoundationDB Exporter](https://github.com/leoluk/fdb_exporter) |
| 9445 | [NVIDIA GPU Exporter](https://github.com/mindprince/nvidia_gpu_prometheus_exporter) |
| 9446 | [Orange Livebox DSL modem Exporter](https://github.com/jeanfabrice/livebox-exporter) |
| 9447 | [Resque Exporter](https://github.com/kaorimatz/resque_exporter) |
| 9448 | [EventStore Exporter](https://github.com/marcinbudny/eventstore_exporter) |
| 9449 | [OMERO.server Exporter ](https://github.com/ome/omero-prometheus-tools) |
| 9450 | [Habitat Exporter](https://github.com/chef/habitat_exporter) |
| 9451 | [Reindexer Exporter](https://github.com/igtulm/reindexer_exporter) |
| 9451 | [Starlink Exporter](https://github.com/joshuasing/starlink_exporter) |
| 9452 | [FreeBSD Jail Exporter](https://github.com/phyber/jail_exporter) |
| 9453 | [midonet-kubernetes](https://github.com/midonet/midonet-kubernetes) |
| 9454 | [NVIDIA SMI Exporter](https://github.com/a0s/nvidia-smi-exporter) |
| 9455 | [iptables Exporter](https://github.com/retailnext/iptables_exporter) |
| 9456 | [AWS Lambda Exporter](https://github.com/mtanda/aws_lambda_exporter) |
| 9457 | [Files Content Exporter](https://github.com/a0s/files-content-exporter) |
| 9458 | [Rocket.Chat Exporter](https://github.com/RocketChat/Rocket.Chat) |
| 9459 | [Yarn Exporter](https://github.com/soloradish/yarn_exporter) |
| 9460 | [HANA Exporter](https://github.com/jenningsloy318/hana_exporter) |
| 9461 | [AWS Lambda read adapter](https://github.com/mtanda/aws_lambda_read_adapter) |
| 9462 | [PHP OPcache Exporter](https://github.com/czhujer/php_opcache_exporter) |
| 9463 | [Virgin Media/Liberty Global Hub3 Exporter](https://github.com/welbymcroberts/hub3_exporter) |
| 9464 | [OpenTelemetry Node.js Prometheus Metric Exporter](https://github.com/open-telemetry/opentelemetry-js/tree/master/packages/opentelemetry-exporter-prometheus) |
| 9465 | [Hetzner Cloud k8s Cloud Controller Manager](https://github.com/hetznercloud/hcloud-cloud-controller-manager) |
| 9466 | [MQTT push gateway](https://github.com/Svedrin/mqtt-pushgateway) |
| 9467 | [nginx-prometheus-shiny-exporter](https://github.com/serge-name/nginx-prometheus-shiny-exporter) |
| 9468 | [nasa-swpc-exporter](https://github.com/cznewt/nasa-swpc-exporter) |
| 9469 | [script_exporter](https://github.com/ricoberger/script_exporter) |
| 9470 | [cachet_exporter](https://github.com/ContaAzul/cachet_exporter) |
| 9471 | [lxc-exporter](https://github.com/czhujer/lxc-exporter) |
| 9472 | [Hetzner Cloud CSI Driver (Controller)](https://github.com/hetznercloud/csi-driver) |
| 9473 | [stellar-core-exporter](https://github.com/stellar/packages/blob/master/stellar-core-prometheus-exporter/stellar-core-prometheus-exporter.py) |
| 9474 | [libvirtd_exporter](https://github.com/vexxhost/libvirtd_exporter) |
| 9475 | [wgipamd](https://github.com/mdlayher/wgipam) |
| 9476 | [immugw exporter](https://github.com/codenotary/immudb)
| 9476 | [OVN Metrics Exporter](https://github.com/ovn-org/ovn-kubernetes/) |
| 9477 | [immuclient exporter](https://github.com/codenotary/immudb)
| 9477 | [CSP Violation Report exporter](https://git.burwell.io/csp_exporter) |
| 9478 | [Sentinel exporter](https://github.com/sportradar/sentinel-exporter) |
| 9479 | [Elasticbeat exporter](https://github.com/trustpilot/beat-exporter)  (filebeat, metricbeat, packetbeat, etc...) |
| 9480 | [Brigade exporter](https://github.com/slok/brigade-exporter) |
| 9481 | [DRBD9 exporter](https://github.com/monzo/drbd9_exporter/) |
| 9482 | [Vector Packet Process (VPP) exporter](https://github.com/FDio/vpp/blob/master/src/vpp/app/vpp_prometheus_export.c) |
| 9483 | [IBM App Connect Enterprise exporter](https://github.com/ot4i/ace-docker) |
| 9484 | [kubedex-exporter](https://github.com/Kubedex/exporter) |
| 9485 | [Emarsys exporter](https://github.com/runtastic/emarsys_exporter) |
| 9486 | [Domoticz exporter](https://github.com/wywywywy/domoticz_exporter) |
| 9487 | [Docker Stats exporter](https://github.com/wywywywy/docker_stats_exporter) |
| 9488 | [BMW Connected Drive exporter](https://github.com/wywywywy/bmw_cd_exporter) |
| 9489 | [Tezos node metrics exporter](https://github.com/ecadlabs/tezos_exporter) |
| 9490 | [Exporter for Docker Libnetwork Plugin for OVN](https://github.com/ovnworks/docker-ovn-driver) |
| 9491 | [Docker Container Stats exporter (`docker ps`)](https://github.com/MOZGIII/docker-ps-exporter) |
| 9492 | [Azure Exporter (Monitor and Usage)](https://gitlab.com/gavinkflam/azure-exporter) |
| 9493 | [ProSAFE Exporter](https://github.com/dalance/prosafe_exporter) |
| 9494 | [Kamailio Exporter](https://github.com/florentchauveau/kamailio_exporter) |
| 9495 | [Ingestor Exporter](https://github.com/bosh-prometheus/ingestor_exporter) |
| 9496 | [389ds/IPA Exporter](https://github.com/terrycain/389ds_exporter) |
| 9497 | [ImmuDB exporter](https://github.com/codenotary/immudb) |
| 9498 | [tp-link HS110 exporter](https://github.com/misach/hs110-exporter.git) |
| 9499 | [Smartthings exporter](https://github.com/kadaan/smartthings_exporter) |
| 9500 | [Cassandra exporter](https://github.com/zegelin/cassandra-exporter) |
| 9501 | [HetznerCloud exporter](https://github.com/promhippie/hcloud_exporter) |
| 9502 | [Hetzner exporter](https://github.com/promhippie/hetzner_exporter) |
| 9503 | [Scaleway exporter](https://github.com/promhippie/scw_exporter) |
| 9504 | [GitHub exporter](https://github.com/promhippie/github_exporter) |
| 9505 | [DockerHub exporter](https://github.com/promhippie/dockerhub_exporter) |
| 9506 | [Jenkins exporter](https://github.com/promhippie/jenkins_exporter) |
| 9507 | [ownCloud exporter](https://github.com/promhippie/owncloud_exporter) |
| 9508 | [ccache exporter](https://github.com/virtualtam/ccache_exporter) |
| 9509 | [Hetzner Storagebox exporter](https://github.com/fleaz/prometheus-storagebox-exporter) |
| 9510 | [Dummy Exporter](https://github.com/kobtea/dummy_exporter) |
| 9511 | [IIS Log Exporter](https://github.com/GrupaPracuj/iislog-prometheus-exporter/) |
| 9512 | [Cloudera exporter](https://github.com/peterloeffler/cloudera_exporter) |
| 9513 | [OpenConfig Streaming Telemetry Exporter](https://github.com/exaring/openconfig-streaming-telemetry-exporter) |
| 9514 | [App Stores exporter](https://github.com/timoa/app-stores-prometheus-exporter) (Google Play & Itunes) |
| 9515 | [swarm-exporter](https://github.com/jeinwag/swarm-exporter) |
| 9516 | [Prometheus Speedtest Exporter](https://github.com/jeanralphaviles/prometheus_speedtest) (or [prometheus-speedtest-exporter](https://github.com/lpicanco/prometheus-speedtest-exporter) in Rust) |
| 9517 | [Matroschka Prober](https://github.com/exaring/matroschka-prober) |
| 9518 | [Crypto Stock Exchange's Funds Exporter](https://github.com/a0s/crypto-funds-exporter) |
| 9519 | [Acurite Exporter](https://github.com/kadaan/acurite_exporter) |
| 9520 | [Swift Health Exporter](https://github.com/sapcc/swift-health-exporter) |
| 9521 | [Ruuvi exporter](https://github.com/joneskoo/ruuvi-prometheus) |
| 9522 | [TFTP Exporter](https://github.com/adobe/prometheus_tftp_exporter) |
| 9523 | [3CX Exporter](https://github.com/digineo/3cx_exporter/) |
| 9524 | [loki_exporter](https://github.com/ricoberger/loki_exporter) |
| 9525 | [Alibaba Cloud Exporter](https://github.com/aylei/aliyun-exporter) |
| 9526 | [kafka_lag_exporter](https://github.com/mbode/kafka_lag_exporter) |
| 9527 | [Netgear Cable Modem Exporter](https://github.com/ickymettle/netgear_cm_exporter) |
| 9528 | [Total Connect Comfort Exporter](https://github.com/ksanislo/tcc-exporter) |
| 9528 | [Prusalink Exporter](https://github.com/mmanjos/prometheus-prusalink-exporter)
| 9529 | [Octoprint exporter](https://github.com/wywywywy/octoprint_exporter) |
| 9530 | [Custom Prometheus Exporter](https://github.com/marckhouzam/custom-prometheus-exporter) |
| 9531 | [JFrog Artifactory Exporter](https://github.com/peimanja/artifactory_exporter) |
| 9532 | [Snyk exporter](https://github.com/lunarway/snyk_exporter) |
| 9533 | [Network Exporter for Cisco API](https://github.com/greenpau/network_exporter) |
| 9534 | [Humio exporter](https://github.com/lunarway/humio_exporter) |
| 9535 | [Cron Exporter](https://github.com/serhatcetinkaya/cronetheus) |
| 9536 | [IPsec exporter](https://github.com/dennisstritzke/ipsec_exporter) |
| 9537 | [CRI-O](https://github.com/kubernetes-sigs/cri-o) |
| 9538 | [Bull Queue](https://github.com/UpHabit/bull_exporter) |
| 9539 | [Dedibox Exporter](https://github.com/FinweVI/dedibox-exporter)
| 9539 | [ModemManager exporter](https://github.com/mdlayher/modemmanager_exporter) |
| 9540 | [EMQ exporter](https://github.com/nuvo/emq_exporter) |
| 9541 | [smartmon_exporter](https://github.com/tobbez/smartmon_exporter) |
| 9542 | [SakuraCloud exporter](https://github.com/sacloud/sakuracloud_exporter) |
| 9543 | [Kube2IAM exporter](https://github.com/jtblin/kube2iam) |
| 9544 | [pgio exporter](https://gitlab.com/ongresinc/pgio) |
| 9545 | [HP iLo4 Exporter](https://github.com/MauveSoftware/ilo4_exporter) |
| 9546 | [pwrstat-exporter](https://github.com/ksanislo/pwrstat-exporter) |
| 9547 | [Patroni exporter](https://github.com/Showmax/patroni-exporter) / [Kea Exporter](https://github.com/mweinelt/kea-exporter) |
| 9548 | [trafficserver exporter](https://github.com/poblahblahblah/trafficserver_exporter) |
| 9549 | [raspberry exporter](https://github.com/DerKnerd/raspberry-exporter) |
| 9550 | [rtl_433 exporter](https://github.com/mhansen/rtl_433_prometheus) |
| 9551 | [hostapd exporter](https://bitbucket.i2cat.net/scm/~miguel_catalan/hostapd_prometheus_exporter.git) |
| 9552 | [Alpine apk exporter](https://github.com/DerKnerd/apk-exporter)
| 9552 | [AWS Elastic Beanstalk Exporter](https://github.com/jeremietharaud/elasticbeanstalk-exporter) |
| 9553 | [Apt exporter](https://github.com/DerKnerd/apt-exporter) |
| 9554 | [ACC Server Manager Exporter](https://github.com/grimsi/accservermanager-backend) |
| 9555 | [SONA exporter](https://wiki.onosproject.org/display/ONOS/SONA%3A+DC+Network+Virtualization) |
| 9556 | [routinator exporter](https://github.com/NLnetLabs/routinator) |
| 9557 | [mysql count exporter](https://github.com/errm/mysql_count_exporter) |
| 9558 | [systemd exporter](https://github.com/povilasv/systemd_exporter) |
| 9559 | [ntp exporter](https://github.com/sapcc/ntp_exporter) |
| 9560 | [SQL queries exporter](https://github.com/albertodonato/query-exporter) |
| 9561 | [qBittorrent exporter](https://github.com/fru1tstand/qbittorrent-exporter) |
| 9562 | [PTV xServer exporter](https://github.com/concrest/ptv-xserver-exporter) |
| 9563 | [Kibana exporter](https://github.com/vladvasiliu/kibana-prometheus-exporter-py) |
| 9564 | [PurpleAir exporter](https://github.com/vlowe/purpleair_exporter) |
| 9565 | [Bminer exporter](https://github.com/hashrabbit/prometheus-bminer-exporter) |
| 9566 | [RabbitMQ CLI Consumer](https://github.com/corvus-ch/rabbitmq-cli-consumer) |
| 9567 | [Alertsnitch](https://gitlab.com/yakshaving.art/alertsnitch) |
| 9568 | [Dell PowerEdge IPMI exporter](https://github.com/CaptainVascular/poweredge_exporter) |
| 9569 | [HVPA Controller](https://github.com/gardener/hvpa-controller) |
| 9570 | [VPA Exporter](https://github.com/gardener/vpa-exporter) |
| 9571 | [Helm Exporter](https://github.com/sstarcher/helm-exporter) |
| 9572 | [ctld exporter](https://github.com/Gandi/ctld_exporter) |
| 9573 | [JKStatus Exporter](https://github.com/romulofagundes/jkstatus_exporter) |
| 9574 | [opentracker Exporter](https://github.com/sbruder/opentracker_exporter) |
| 9575 | [PowerAdmin Server Monitor Exporter](https://github.com/FXinnovation/poweradmin_exporter) |
| 9576 | [ExaBGP Exporter](https://github.com/lusis/exabgp_exporter) |
| 9577 | [Syslog-NG Exporter](https://github.com/brandond/syslog_ng_exporter) |
| 9578 | [aria2 Exporter](https://github.com/sbruder/aria2_exporter) |
| 9579 | [iPerf3 Exporter](https://github.com/edgard/iperf3_exporter) |
| 9580 | [Azure Service Bus Exporter](https://github.com/marcinbudny/servicebus_exporter) |
| 9581 | [CodeNotary vcn Exporter](https://github.com/vchain-us/vcn-k8s) |
| 9582 | [Logentries/Rapid7 Exporter](https://github.com/Diogo-Costa/logentries_exporter) |
| 9583 | [Signatory a remote operation signer for Tezos](https://github.com/ecadlabs/signatory) |
| 9584 | [BunnyCDN exporter](https://github.com/permutive/bunnycdn_exporter) |
| 9585 | [Opvizor Performance Analyzer process exporter](https://github.com/opvizor/process-exporter) |
| 9586 | WireGuard exporter:  [Rust (wg(8))](https://github.com/MindFlavor/prometheus_wireguard_exporter), [Go (native)](https://github.com/mdlayher/wireguard_exporter) |
| 9587 | [nfs-ganesha exporter](https://github.com/Gandi/ganesha_exporter) |
| 9588 | [ltsv-tailer exporter](https://github.com/hirose31/ltsv-tailer) |
| 9589 | [goflow exporter](https://github.com/cloudflare/goflow) |
| 9590 | [Flow Exporter](https://github.com/neptune-networks/flow-exporter) |
| 9591 | [SRCDS Exporter](https://github.com/991jo/srcds_exporter) |
| 9592 | [GCP Quota Exporter](https://github.com/mintel/gcp-quota-exporter) |
| 9593 | [Lighthouse Exporter](https://github.com/pkesc/prometheus_lighthouse_exporter) |
| 9594 | [Plex Exporter](https://github.com/arnarg/plex_exporter) |
| 9595 | [Netio Exporter](https://github.com/tomsajan/netio-exporter) |
| 9596 | [Azure Elastic SQL Exporter](https://github.com/benclapp/azure_elastic_sql_exporter) |
| 9597 | [GitHub Vulnerability Alerts Exporter](https://github.com/ZeitOnline/github_vulnerability_exporter) |
| 9598 | [Vector Logs & Metrics Router Exporter](https://github.com/timberio/vector) |
| 9599 | [Pirograph Exporter](https://github.com/marco-m/pirograph), [Liquidsoap](https://www.liquidsoap.info) |
| 9600 | [CircleCI Exporter](https://github.com/kronostechnologies/prometheus-exporter-circleci) |
| 9601 | [MessageBird Exporter](https://github.com/roaldnefs/messagebird_exporter) |
| 9602 | [Modbus Exporter](https://github.com/RichiH/modbus_exporter) |
| 9603 | [Xen Exporter (using xenlight)](https://github.com/Gandi/xenlight_exporter) |
| 9604 | [XMPP Blackbox Exporter](https://github.com/horazont/prometheus-xmpp-blackbox-exporter) |
| 9605 | [fping-exporter](https://github.com/schweikert/fping-exporter) |
| 9606 | [ecr-exporter](https://github.com/ministryofjustice/prometheus_ecr_exporter) |
| 9607 | [Raspberry Pi Sense HAT Exporter](https://github.com/mhansen/sense_hat_exporter) |
| 9608 | [Ironic Prometheus Exporter](https://github.com/metal3-io/ironic-prometheus-exporter) |
| 9609 | [netapp exporter](https://github.com/jenningsloy318/netapp_exporter) |
| 9610 | [kubernetes_exporter](https://github.com/shalb-docker/kubernetes_exporter) |
| 9611 | [speedport_exporter](https://gitlab.com/chrko/speedport-exporter) |
| 9612 | [GitHub Exporter](https://github.com/xrstf/github_exporter) |
| 9613 | [Azure Health Exporter](https://github.com/FXinnovation/azure-health-exporter) |
| 9614 | [NUT upsc Exporter](https://github.com/jzck/prometheus-upsc-exporter) |
| 9615 | [Mellanox mlx5 Exporter](https://github.com/david-macmahon/prometheus-mlx5-exporter) |
| 9616 | [Mailgun Exporter](https://github.com/missionlane/prometheus-mailgun-exporter) |
| 9617 | [PI-Hole Exporter](https://github.com/eko/pihole-exporter) |
| 9618 | [stellar-account-exporter](https://github.com/stellar/stellar-account-prometheus-exporter) |
| 9619 | [stellar-horizon-exporter](https://github.com/stellar/stellar-horizon-prometheus-exporter) |
| 9620 | [rundeck_exporter](https://github.com/phsmith/rundeck_exporter) |
| 9621 | [OpenNebula exporter](https://github.com/jorisdevrede/one_exporter) |
| 9622 | [BMC exporter](https://github.com/gebn/bmc_exporter) |
| 9623 | [TC4400 exporter](https://github.com/markuslindenberg/tc4400_exporter) |
| 9624 | [Pact Broker Exporter](https://github.com/pperzyna/pactbroker_exporter) |
| 9625 | [Bareos Exporter](https://github.com/dreyau/bareos_exporter/) |
| 9626 | [hockeypuck](https://github.com/hockeypuck/hockeypuck) |
| 9627 | [Artifactory Exporter](https://github.com/mikejoh/artifactory-exporter) |
| 9628 | [Solace PubSub+ Exporter](https://github.com/dabgmx/solace_exporter) |
| 9629 | [Prometheus GitLab notifier](https://github.com/FUSAKLA/prometheus-gitlab-notifier) |
| 9630 | [nftables exporter](https://github.com/Sheridan/nftables_exporter) or [FreeBSD pfctl Exporter](https://github.com/tykling/pfctl_exporter)|
| 9631 | [A OP5 Monitor exporter](https://github.com/opsdis/monitor-exporter) |
| 9632 | [Belkin Wemo Insight exporter (WIP)](https://github.com/sbates130272/wemo-exporter) or [certmonger exporter](https://github.com/yrro/certmonger-exporter)|
| 9633 | [smartctl exporter](https://github.com/Sheridan/smartctl_exporter) |
| 9634 | [Aerospike ttl exporter](https://github.com/Alb0t/aerospike-ttl-exporter) |
| 9635 | [Fail2Ban Exporter](https://github.com/lfuelling/fail2ban-exporter)
| 9635 | [PuppetDB Exporter](https://github.com/camptocamp/prometheus-puppetdb-exporter) |
| 9636 | [Exim4 Exporter](https://github.com/gvengel/exim_exporter) |
| 9637 | [KubeVersion Exporter](https://github.com/ricoberger/kubeversion-exporter) |
| 9638 | [A Icinga2 exporter](https://github.com/opsdis/icinga2-exporter) |
| 9639 | [Tinkerforge Brickd Exporter](https://github.com/vetinari/brickd_exporter)
| 9639 | [Scriptable JMX Exporter](https://github.com/eiiches/scriptable-jmx-exporter) |
| 9640 | [Logstash Output Exporter](https://github.com/SpencerMalone/logstash-output-prometheus) |
| 9641 | [MQTT2Prometheus](https://github.com/hikhvar/mqtt2prometheus)
| 9641 | [CoTURN exporter](https://github.com/coturn/coturn) |
| 9642 | [Bugsnag Exporter](https://github.com/ZeitOnline/bugsnag_exporter) |
| 9643 | [Cisco ACI exporter](https://github.com/opsdis/aci-exporter) |
| 9644 | [Exporter for grouped process](https://github.com/k1LoW/grouped_process_exporter) |
| 9645 | [Burp exporter](https://github.com/svalouch/burp_exporter) |
| 9646 | [Locust Exporter](https://github.com/ContainerSolutions/locust_exporter) |
| 9647 | [Docker Exporter](https://github.com/shalb-docker/docker_exporter) |
| 9648 | [NTPmon exporter](http://github.com/paulgear/ntpmon) |
| 9649 | [Logstash Exporter](https://github.com/Wing924/logstash-exporter) <br> [Logstash Pipeline Exporter](https://github.com/piequi/prometheus-logstash-pipeline-exporter) |
| 9650 | [Keepalived Exporter](https://github.com/gen2brain/keepalived_exporter) |
| 9651 | [Storj Exporter](https://github.com/anclrii/Storj-Exporter) |
| 9652 | [Praefect Exporter](https://gitlab.com/gitlab-org/gitaly/tree/master/cmd/praefect) |
| 9653 | [Jira Issues Exporter](https://github.com/ZeitOnline/jira_exporter) |
| 9654 | [Kuryr-Kubernetes Controller](https://github.com/openshift/kuryr-kubernetes)
| 9654 | [Ansible Galaxy Exporter](https://github.com/mesaguy/galaxy-exporter) |
| 9655 | [Kuryr-Kubernetes CNI](https://github.com/openshift/kuryr-kubernetes)
| 9655 | [kube-netc Exporter](https://github.com/nirmata/kube-netc) |
| 9656 | [Matrix](https://github.com/matrix-org/synapse/blob/master/docs/metrics-howto.md) |
| 9657 | [Krill exporter](https://github.com/NLnetLabs/krill) |
| 9658 | [SAP Hana SQL Exporter](https://github.com/ulranh/hana_sql_exporter) |
| 9659 | [ECS task metadata exporter](https://github.com/Clever/ecs-task-metadata-exporter)
| 9659 | [Absent Metrics Operator](https://github.com/sapcc/absent-metrics-operator) |
| 9660 | [Kaiterra Laser Egg Exporter](https://github.com/mhansen/kaiterra_laser_egg_exporter) |
| 9661 | [Hashpipe Exporter](https://github.com/david-macmahon/rb-hashpipe) |
| 9662 | [PMS5003 Particulate Matter Sensor Exporter](https://github.com/mhansen/breathe) |
| 9663 | [SAP NWRFC Exporter](https://github.com/ulranh/sapnwrfc_exporter) |
| 9664 | [Linux HA ClusterLabs exporter](https://github.com/ClusterLabs/ha_cluster_exporter) |
| 9665 | [Senderscore Exporter](https://github.com/MauveSoftware/senderscore_exporter) / [Juniper Junos Exporter](https://github.com/lampwins/junos_exporter) |
| 9666 | [Alertmanager Silences Exporter](https://github.com/FXinnovation/alertmanager-silences-exporter) |
| 9667 | [SMTPD Exporter](https://github.com/xsteadfastx/smtpd_exporter) |
| 9668 | [SUSE's SAP HANA Exporter](https://github.com/SUSE/hanadb_exporter) |
| 9669 | [panopticon native metrics](https://github.com/Feeld/panopticon) |
| 9670 | [flare native metrics](https://github.com/Feeld/flare) |
| 9671 | [AWS EC2 Spot Exporter](https://github.com/patcadelina/ec2-spot-exporter) |
| 9672 | [AirControl CO2 Exporter](https://github.com/gebi/co2exporter) |
| 9673 | [CO2 Monitor Exporter](https://github.com/markuslindenberg/co2monitor_exporter) |
| 9674 | [Google Analytics Exporter](https://github.com/xplorfin/googleanalytics_exporter) |
| 9675 | [Docker Swarm Exporter](https://github.com/tomcat-engineering/docker_swarm_exporter) |
| 9676 | [Hetzner Traffic Exporter](https://github.com/UweOhse/hetzner-traffic-exporter) |
| 9677 | [AWS ECS Exporter](https://github.com/bevers222/ecs-exporter) |
| 9678 | [IRCd user exporter](https://github.com/dgl/prometheus-ircd-user-exporter) |
| 9679 | [AWS Health Exporter ](https://github.com/vladvasiliu/aws-health-exporter-rs) |
| 9680 | [SUSE's SAP Host Exporter](https://github.com/SUSE/sap_host_exporter) |
| 9681 | [MyFitnessPal Exporter](https://github.com/lausser/myfitnesspal_exporter) |
| 9682 | [Powder Monkey](https://github.com/sapcc/powder-monkey) |
| 9683 | [Infiniband Exporter](https://github.com/guilbaults/infiniband-exporter) |
| 9684 | [Kibana Standalone Exporter](https://github.com/chamilad/kibana-prometheus-exporter) |
| 9685 | [Eideticom](http://www.eideticom.com) NoLoad Metric Exporter |
| 9686 | [AWS EC2 Exporter](https://github.com/0x0I/aws_ec2_exporter) |
| 9687 | [Gitaly Blackbox Exporter](https://gitlab.com/gitlab-org/gitaly) |
| 9688 | BigBlueButton Exporter: [Go](https://github.com/baltuonis/prometheus-bigbluebutton-exporter), [Python](https://github.com/greenstatic/bigbluebutton-exporter) |
| 9689 | [LAN Server Modbus Exporter](https://github.com/MarcusCalidus/lan-server-modbus) |
| 9690 | [TCP Longterm Connection Exporter](https://github.com/culpinnis/tcp_established_exporter) |
| 9691 | [Celery/Redis Exporter](https://github.com/ZeitOnline/celery_redis_prometheus) |
| 9692 | [GCP GCE Exporter](https://github.com/0x0I/gcp-gce-exporter) |
| 9693 | [Sigma Air Manager Exporter](https://github.com/MarcusCalidus/sigma-air-manager-exporter) |
| 9694 | [Per-User usage Exporter for Cisco XE LNSs](https://github.com/TheHolm/cisco-lns-promethius-exported) |
| 9695 | [CIFS Exporter](https://github.com/shibumi/cifs-exporter) |
| 9696 | [PagerDuty Exporter](https://github.com/atbagan/pd-exporter) |
| 9697 | [Tendermint Blockchain Exporter](https://github.com/dmitry-ee/tendermint-prometheus-exporter) |
| 9698 | [Integrated Dell Remote Access Controller (iDRAC) Exporter](https://github.com/greenpau/idrac_exporter) |
| 9699 | [Pyncette Exporter](https://github.com/tibordp/pyncette/blob/master/src/pyncette/prometheus.py) |
| 9700 | [Jitsi Meet Exporter](https://github.com/xsteadfastx/jitsiexporter) |
| 9701 | [Workbook exporter](https://github.com/tobiasbp/workbook_exporter) |
| 9702 | [HomePlug PLC exporter](https://github.com/brandond/homeplug_exporter) |
| 9703 | [Vircadia](https://github.com/kasenvr/project-athena) |
| 9704 | [Linux TC exporter](https://github.com/fbegyn/tc_exporter) |
| 9705 | [UPC Connect Box Exporter](https://github.com/mbugert/connectbox-prometheus) |
| 9706 | [Postfix exporter](https://github.com/vinted/postfix-exporter) |
| 9706 | [AWS EFA exporter](https://github.com/aws-samples/awsome-distributed-training/tree/main/4.validation_and_observability/3.efa-node-exporter) |
| 9707 | [Radarr exporter](https://github.com/onedr0p/radarr-exporter) |
| 9708 | [Sonarr exporter](https://github.com/onedr0p/sonarr-exporter) |
| 9709 | [float_exporter](https://github.com/tobiasbp/float_exporter)
| 9709 | [Hadoop HDFS FSImage Exporter](https://github.com/marcelmay/hadoop-hdfs-fsimage-exporter) |
| 9710 | [fortigate_exporter](https://github.com/bluecmd/fortigate_exporter) as well as [nut-exporter](https://github.com/twiedenbein/prometheus-nut-exporter) |
| 9711 | [Cloudflare Flan Scan report exporter](https://github.com/MauveSoftware/flan_exporter) |
| 9712 | [Siemens S7 PLC exporter](https://github.com/MarcusCalidus/s7-plc-exporter) |
| 9713 | [GlusterFS Exporter](https://github.com/gluster/gluster-prometheus) |
| 9714 | [Fritzbox exporter](https://github.com/pkern/prometheus-fritzbox-exporter) |
| 9715 | [TwinCAT ADS Web Service exporter](https://github.com/MarcusCalidus/twincat-ads-webservice-exporter) |
| 9716 | [Signald webhook receiver](https://github.com/dgl/alertmanager-webhook-signald) |
| 9717 | [TPLink EasySmart Switch Exporter](https://github.com/thelastguardian/tplinkexporter) |
| 9718 | [Warp10 Exporter](https://github.com/centreon/warp10-sensision-exporter) |
| 9719 | [Pgpool-II Exporter](https://github.com/pgpool/pgpool2_exporter) |
| 9720 | [Moodle DB Exporter](https://github.com/debugloop/moodledb_exporter) |
| 9721 | [GTP Exporter](https://github.com/wmnsk/gtp_exporter) |
| 9722 | [TfL Cycles Exporter](https://github.com/gebn/tflcycles_exporter) |
| 9723 | [OpenVPN AAD Authenticator](https://github.com/jkroepke/openvpn_aad_authenticator) |
| 9724 | [FreeSWITCH Exporter](https://github.com/znerol/prometheus-freeswitch-exporter) |
| 9725 | [sunnyboy_exporter](https://github.com/roidelapluie/sunnyboy_exporter) |
| 9726 | [Python RQ Exporter](https://github.com/mdawar/rq-exporter) |
| 9727 | [CTDB Exporter](https://github.com/jf-guillou/ctdb_exporter) |
| 9728 | [NGINX-RTMP Exporter](https://github.com/mauricioabreu/nginx_rtmp_prometheus) |
| 9729 | [libvirtd_exporter](https://git.cyberia.club/services/libvirtd_exporter) |
| 9730 | [lynis_exporter](https://github.com/MauveSoftware/lynis_exporter) |
| 9731 | [Nebula Exporter (unified exporter for broadcasters)](https://github.com/immstudios/promexp) |
| 9732 | [nftables_exporter](https://github.com/Intrinsec/nftables_exporter) |
| 9733 | [honeypot_exporter](https://github.com/Intrinsec/honeypot_exporter) |
| 9734 | [A10-Networks Prometheus Exporter](https://github.com/a10networks/PrometheusExporter) |
| 9735 | [WebWeaver](https://www.webweaver.de) |
| 9736 | [MongoDB Query Exporter](https://github.com/patrick246/mongodb-query-exporter) |
| 9737 | [Folding@home Exporter](https://github.com/jtai/foldingathome_exporter) |
| 9738 | [Processor Counter Monitor Exporter](https://github.com/opcm/pcm) |
| 9739 | [Kafka Consumer Lag Monitoring](https://github.com/omarsmak/kafka-consumer-lag-monitoring) |
| 9740 | [flightdeck](https://github.com/mdlayher/flightdeck) |
| 9741 | [IBM Spectrum Exporter](https://github.com/topine/ibm-spectrum-exporter) |
| 9742 | [Nature Remo E series Exporter](https://github.com/sorah/remo-e-exporter)
| 9742 | [transmission-exporter](https://github.com/dominikh/go-transmission/tree/master/cmd/transmission-exporter) |
| 9743 | [sma-exporter](https://github.com/dr0ps/sma_exporter) |
| 9744 | [NSX-T Exporter](https://github.com/jk8s/nsxt_exporter)
| 9744 | [Waveplus Radon Sensor Exporter](https://github.com/jeremybz/waveplus_exporter) |
| 9745 | [Cryptowat Exporter](https://github.com/nbarrientos/cryptowat_exporter) |
| 9746 | [LDAP_exporter.py](https://github.com/CJosso/ldap_exporter.py)
| 9746 | [supercronic](https://github.com/aptible/supercronic/) |
| 9747 | [TED5000 Energy monitor exporter](https://github.com/prg3/ted5000_exporter)
| 9747 | [spectrum_virtualize_exporter](https://github.com/bluecmd/spectrum_virtualize_exporter) |
| 9747 | [StatusPage Exporter](https://github.com/sergeyshevch/statuspage-exporter) |
| 9748 | [cloudstats_exporter](https://launchpad.net/cloudstats) |
| 9749 | [Maddy Mail Server metrics endpoint](https://github.com/foxcpp/maddy) |
| 9750 | [c-lightning prometheus exporter](https://github.com/lightningd/plugins/tree/master/prometheus) |
| 9751 | [OpenRCT2 Prometheus Exporter](https://github.com/terinjokes/openrct2-prometheus-exporter) |
| 9752 | [VMWare VC Exporter](https://github.com/Intrinsec/govc_exporter) |
| 9753 | [Alertmanager Exporter](https://github.com/shalb/alertmanager-exporter) |
| 9754 | [Libreswan IPsec Traffic Exporter](https://github.com/drabo/ipsec_traffic_exporter) |
| 9755 | [OpenWeatherMap Exporter](https://github.com/Tenzer/openweathermap-exporter) [[alternative with support for the Air Pollution API](https://github.com/m-rtijn/openweathermap_exporter)]|
| 9756 | [GitHub API rate limit Exporter](https://github.com/lunarway/github-ratelimit-exporter) |
| 9756 | [sma-inverter-exporter](https://github.com/dr0ps/sma_inverter_exporter) |
| 9757 | [Intel® Optane™ PMCE Exporter (aka. IPMCTL Exporter)](https://github.com/intel/ipmctl-exporter) |
| 9758 | [SUSE Saptune exporter](https://github.com/SUSE/saptune) |
| 9759 | [AWS Subnet Exporter](https://github.com/xrstf/aws_exporter) |
| 9760 | [VEEAM AHVProxy Exporter](https://github.com/claranet/veeam-ahvproxy-exporter) |
| 9761 | [SML Exporter](https://github.com/mweinelt/sml-exporter) |
| 9762 | [Neon Service Standard Exporter](https://github.com/nforgeio/neonKUBE) |
| 9763 | [Synology ActiveBackup Exporter](https://github.com/codemonauts/activebackup-prometheus-exporter) |
| 9764 | [Mercure](https://mercure.rocks) |
| 9765 | [SGX exporter](https://github.com/woju/prometheus-sgx-exporter) |
| 9766 | [DockerHub Rate-Limit Exporter](https://github.com/hairyhenderson/dockerhub_ratelimit_exporter) |
| 9767 | [FreeBSD RCTL Exporter](https://github.com/yo000/rctl_exporter) |
| 9768 | [DockerHub Ratelimit Exporter](https://github.com/dohq/dockerhub_ratelimit_exporter) |
| 9769 | [Altaro Backup Exporter](https://github.com/raph2i/altaro_backup_exporter) |
| 9770 | [Hilink exporter](https://github.com/eliecharra/hilink-exporter), [rsync.net exporter](https://github.com/yrro/rsync.net-exporter) |
| 9771 | [Synology Backup Exporter](https://github.com/raph2i/synology_backup_exporter) |
| 9772 | [NJmon Exporter](https://github.com/crooks/njmon_exporter) |
| 9773 | [Philips Hue Exporter](https://github.com/aexel90/hue_exporter) |
| 9773 | [SHA Exporter](https://github.com/crooks/sha_exporter) |
| 9774 | [MP707 exporter](https://github.com/nradchenko/mp707_exporter) |
| 9775 | [GitLab CI Server Exporter](https://gitlab.com/rsrchboy/gitlab_ciserver_exporter) |
| 9776 | [alertmanager-filter](https://github.com/swoga/alertmanager-filter) |
| 9777 | [ufiber-exporter](https://github.com/swoga/ufiber-exporter) |
| 9778 | [Octopus Energy Exporter](https://github.com/jamie-34254/octoexporter) |
| 9779 | [Kubernetes Summary Exporter](https://github.com/utilitywarehouse/kube-summary-exporter) |
| 9780 | [Hitron CODA Cable Modem Exporter](https://github.com/hairyhenderson/hitron_coda_exporter) (or [Sagemcom F@st Exporter](https://github.com/hairyhenderson/sagemcom_fast_exporter))|
| 9781 | [TCP traceroute exporter](https://github.com/jeanfabrice/prometheus-tcptraceroute-exporter) |
| 9782 | [RabbitMQ cluster operator](https://github.com/rabbitmq/cluster-operator) |
| 9783 | [ServerTech Exporter](https://github.com/tynany/servertech_exporter) |
| 9784 | [Shelly Exporter](https://github.com/aexel90/shelly_exporter) |
| 9785 | [Pathvector](https://github.com/natesales/pathvector) |
| 9786 | [ArvanCloud exporter](https://github.com/arvancloud/ar-prometheus-exporter) |
| 9787 | [fritzbox_exporter](https://github.com/pdreker/fritzbox_exporter) |
| 9788 | [T-Rex NVIDIA GPU Miner Exporter](https://github.com/dennisstritzke/trex_exporter) |
| 9789 | [Lagerist](https://github.com/Svedrin/lagerist) Disk latency exporter |
| 9790 | [Sentry Exporter](https://github.com/italux/sentry-prometheus-exporter) to collect issues & events metrics from your projects |
| 9791 | [openhab_exporter](https://github.com/pdreker/openhab_exporter) |
| 9792 | [smartrg808ac_exporter](https://github.com/AdamIsrael/smartrg808ac_exporter) |
| 9793 | [X.509 Certificate Exporter](https://github.com/enix/x509-certificate-exporter) |
| 9794 | [Lenovo XClarity Exporter](https://github.com/crooks/xclarity_exporter) or [OpenOTP Exporter](https://github.com/crooks/openotp_exporter) |
| 9795 | [Prometheus Eaton UPS Exporter](https://github.com/psyinfra/prometheus-eaton-ups-exporter) |
| 9796 | [alertdog webhook](https://github.com/errm/alertdog) |
| 9797 | [dmarc-metrics-exporter](https://github.com/jgosmann/dmarc-metrics-exporter) |
| 9798 | [slurm-job-exporter](https://github.com/guilbaults/slurm-job-exporter) |
| 9799 | [prommsd](https://github.com/G-Research/prommsd) - Prometheus Monitoring Safety Device; alert roundtrip tester |
| 9800 | [Akamai Global Traffic Management Metrics Exporter](https://github.com/akamai/akamai-gtm-metrics-exporter) |
| 9801 | [Akamai Edge DNS Traffic Exporter](https://github.com/akamai/akamai-edgedns-traffic-exporter) |
| 9802 | [blackbox websocket exporter](https://github.com/smohsensh/blackbox-websocket-exporter) |
| 9803 | [site24x7 Exporter](https://github.com/svenstaro/site24x7_exporter) |
| 9804 | [gnmic gNMI CLI Client and Collector](https://github.com/karimra/gnmic) |
| 9805 | [traceroute exporter](https://github.com/jefsg/traceroute-exporter) |
| 9806 | [mpd exporter](https://git.sr.ht/~matthiasbeyer/prometheus-mpd-exporter) |
| 9807 | [Sunspec Solar Energy Exporter](https://github.com/inosion/prometheus-sunspec-exporter) |
| 9808 | [Celery Exporter](https://github.com/danihodovic/celery-exporter) |
| 9809 | [ct-exporter](https://github.com/Hsn723/ct-exporter) |
| 9810 | [rtrtr exporter](https://github.com/NLnetLabs/rtrtr) |
| 9811 | [zrepl internal exporter](https://github.com/zrepl/zrepl) |
| 9812 | [FreeRADIUS exporter](https://github.com/semaphor-dk/freeradius_exporter) |
| 9813 | [IBM MQ Appliance exporter](https://github.com/fitchos/mqa-prometheus) |
| 9814 | [strongSwan/IPSec/vici Exporter](https://github.com/jlti-dev/ipsec_exporter) |
| 9815 | [Asterisk Exporter](https://github.com/robinmarechal/asterisk_exporter) |
| 9816 | [openrc-exporter](https://git.sr.ht/~tomleb/openrc-exporter) |
| 9817 | [Starlink Exporter (SpaceX)](https://github.com/danopstech/starlink_exporter) |
| 9818 | [Time Exporter](https://github.com/dmitry-ee/time_exporter) |
| 9819 | [puppet-agent-exporter](https://github.com/retailnext/puppet-agent-exporter) |
| 9820 | [Christ Elektronik CLM5IP Exporter](https://github.com/christmann/clm5ip_exporter/) |
| 9821 | [cgroups_exporter](https://github.com/phpHavok/cgroups_exporter) |
| 9822 | [Meraki dashboard data exporter using API](https://github.com/TheHolm/meraki-dashboard-promethus-exporter) |
| 9823 | [Grafana Alerts Exporter](https://github.com/robinmarechal/grafana_alerts_exporter) |
| 9824 | [Chia Node Exporter](https://github.com/speedmann/prometheus-chia-exporter) |
| 9825 | [Helium miner (validator) exporter](https://github.com/tedder/miner_exporter) |
| 9826 | [CraftBeerPi exporter](https://github.com/jo-hannes/craftbeerpi_exporter) |
| 9827 | [Jenkins node status exporter](https://github.com/arsiesys/jenkins-node-state-exporter) |
| 9828 | [4D Server exporter](https://github.com/ThomasMaul/Prometheus_4D_Exporter) |
| 9829 | [Helium hotspot exporter](https://github.com/tedder/helium_hotspot_exporter) |
| 9830 | [IPTables/NFTables exporter](https://github.com/klausman/nfprom) |
| 9831 | [RctMon - RCT Inverter metrics extractor](https://github.com/svalouch/rctmon) |
| 9832 | [P1Exporter - Dutch Electricity Smart Meter Exporter](https://github.com/TheDutchMC/prometheus-p1-exporter) |
| 9833 | [Graylog Server Exporter](https://github.com/Graylog2/graylog2-server/) |
| 9834 | [Jarvis Standing Desk Exporter](https://github.com/hairyhenderson/jarvis_exporter/) |
| 9835 | [Nvidia GPU Exporter (utkuozdemir)](https://github.com/utkuozdemir/nvidia_gpu_exporter) |
| 9836 | [JetBrains Floating License Server Exporter](https://github.com/mkreu/jetbrains-fls-exporter) |
| 9837 | [Steam Exporter (A2S_INFO)](https://github.com/xperimental/steam-exporter) |
| 9838 | [Halon exporter](https://github.com/tobiasbp/halon_exporter) |
| 9839 | [What Active Users Exporter](https://github.com/stfsy/prometheus-what-active-users-exporter) |
| 9840 | [Kafka Connect exporter](https://github.com/findelabs/kafka-connect-exporter-rs) |
| 9841 | [A2S Exporter](https://github.com/armsnyder/a2s-exporter) |
| 9842 | [Butler SOS (Qlik Sense monitoring tool) Exporter](https://github.com/ptarmiganlabs/butler-sos) |
| 9843 | [Butler (Qlik Sense DevOps toolbox) Exporter](https://github.com/ptarmiganlabs/butler). WIP
| 9843 | [Butler CW (Qlik Sense cache warming tool) Exporter](https://github.com/ptarmiganlabs/butler-cw). WIP |
| 9844 | [8430FT Exporter](https://github.com/dernasherbrezon/8430ft_exporter) |
| 9845 | [LVM exporter](https://github.com/hansmi/prometheus-lvm-exporter) |
| 9846 | [Cluster Exporter](https://github.com/GSI-HPC/prometheus-cluster-exporter) |
| 9847 | [StayRTR Exporter](https://github.com/bgp/stayrtr) |
| 9848 | [Pimoroni Enviro and Enviro+ environmental monitoring sensor exporter](https://github.com/terradolor/prometheus-enviro-exporter) |
| 9849 | [modbusrtu_exporter](https://github.com/dernasherbrezon/modbusrtu_exporter) |
| 9850 | [Monnit Sensors MQTT Exporter](https://github.com/braxton9460/monnit-mqtt-exporter) WIP |
| 9851 | [SCTP Exporter](https://github.com/philipfoulkes/sctp_exporter) |
| 9852 | [Starwind vSAN Exporter](https://github.com/evoicefire/starwind-vsan-exporter) |
| 9853 | [JDBC Exporter](https://github.com/ThePrez/prometheus-exporter-jdbc) |
| 9854 | [pgBackRest Exporter](https://github.com/woblerr/pgbackrest_exporter) |
| 9855 | [Prow Exporter](https://github.com/xrstf/prow_exporter) |
| 9856 | [iRODS Exporter](https://github.com/lexis-project/-irods-prometheus-exporter) |
| 9857 | [Bobcat Exporter](https://github.com/pperzyna/bobcat_exporter) |
| 9858 | [Sysload Exporter](https://github.com/egmc/sysload_exporter) |
| 9859 | [Tesla Wall Connector Exporter](https://github.com/benclapp/tesla_wall_connector_exporter) |
| 9860 | [Noether Exporter](https://github.com/cartesi/noether) |
| 9861 | [IQair Exporter](https://github.com/Packetslave/iqair_exporter) |
| 9862 | [sensatronics_exporter](https://github.com/gerberprototyping/sensatronics_exporter) |
| 9863 | [Zulip Exporter](https://github.com/Digitalist-Open-Cloud/Zulip-Exporter) |
| 9864 | [Radio Thermostat Exporter](https://github.com/andrewlow/radio-thermostat-exporter) |
| 9865 | [Alamos FE2 Exporter](https://github.com/codemonauts/prometheus-fe2-exporter) |
| 9866 | [rtrmon](https://github.com/bgp/stayrtr) (separate deamon in stayrtr repo) |
| 9867 | [nfs-subdir-external-provisioner-exporter](https://github.com/weibeld/nfs-subdir-external-provisioner-exporter) |
| 9868 | [CVMFS exporter](https://github.com/guilbaults/cvmfs-exporter) |
| 9869 | [Clash Prometheus Exporter](https://github.com/Fizzadar/clash-prometheus-exporter) |
| 9870 | [Siebel Exporter](https://github.com/barkadron/siebel_exporter) |
| 9871 | [Tesla Powerwall Exporter](https://github.com/foogod/powerwall_exporter) |
| 9872 | [File Exporter](https://github.com/weibeld/file-exporter) |
| 9873 | [MQ Exporter](https://github.com/agebhar1/mq_exporter) |
| 9874 | [Personal Weather Station Exporter](https://github.com/JohnOrthoefer/pws-exporter) |
| 9875 | [OTRS Exporter](https://github.com/JulianDroste/otrs_exporter), [prometheus-dcache-exporter](https://gitlab.com/calestyo/prometheus-dcache-exporter) |
| 9876 | [energomera-exporter Energomera's electricity meter exporter](https://github.com/peak-load/energomera_exporter), [dCache Exporter](https://github.com/dcache/dcache) |
| 9877 | [Clash exporter](https://github.com/elonzh/clash_exporter) |
| 9878 | [Prometheus Relay Exporter](https://github.com/hhromic/prometheus-relay-exporter) |
| 9879 | [Prometheus VMware ESXi exporter](https://github.com/devinotelecom/prometheus-vmware-exporter) yet to be updated [PR](https://github.com/devinotelecom/prometheus-vmware-exporter/pull/22) |
| 9880 | [lanstats_exporter](https://github.com/shusugmt/lanstats_exporter) |
| 9881 | [RADIUS exporter](https://github.com/devon-mar/radius-exporter) |
| 9882 | [PODMAN exporter](https://github.com/containers/prometheus-podman-exporter) |
| 9883 | [Prometheus HTML exporter](https://github.com/GusAntoniassi/prometheus-html-exporter) (under development) |
| 9884 | [Borg backup exporter](https://github.com/k0ral/borg-exporter) |
| 9885 | [Tesla exporter](https://github.com/wywywywy/tesla-prometheus-exporter) |
| 9886 | [RouterOS exporter](https://github.com/welbymcroberts/routeros_exporter) |
| 9887 | [Salicru EQX inverter](https://github.com/alejandroscf/prometheus_salicru_exporter) |
| 9888 | [Volume Exporter](https://github.com/mnadeem/volume_exporter) |
| 9889 | [CloudVector MicroSensor Exporter](https://github.com/arecabay) |
| 9890 | [Weaponry pgSCV](https://github.com/weaponry/pgscv) for PostgreSQL environments |
| 9891 | [Dell/EMC XtremIO Exporter](https://github.com/cthiel42/prometheus-xtremio-exporter) |
| 9892 | [Pimoroni Enviro+ Exporter](https://github.com/sterlingphoenix/enviroplus_exporter) |
| 9893 | [SONiC Exporter](https://github.com/kamelnetworks/sonic_exporter) |
| 9894 | [Opflex-agent Exporter](https://github.com/noironetworks/opflex/blob/master/docs/prometheus.md) |
| 9895 | [Opflex-server Exporter](https://github.com/noironetworks/opflex/blob/master/docs/prometheus.md) |
| 9896 | [py-air-control Air Quality Exporter](https://github.com/urbas/py-air-control-exporter) |
| 9897 | [Kubernetes Cloud Cost Exporter](https://github.com/agilestacks/korral) |
| 9898 | [FreeBSD NFS Exporter](https://github.com/Axcient/freebsd-nfs-exporter) |
| 9899 | [Kafka Configs Metrics Exporter](https://github.com/EladLeev/kafka-config-metrics) |
| 9900 | [NVMe Exporter](https://github.com/yongseokoh/nvme_exporter) |
| 9901 | [Envoy proxy](https://github.com/envoyproxy/envoy), since [v1.7.0](https://www.envoyproxy.io/docs/envoy/v1.7.0/intro/version_history#id1) ([doc](https://www.envoyproxy.io/docs/envoy/latest/operations/admin#get--stats?format=prometheus)) |
| 9902 | [Andrews & Arnold line status exporter](https://github.com/daveio/aaisp-exporter) |
| 9903 | [strongswan/libreswan IPsec stats exporter](https://github.com/sergeymakinen/ipsec_exporter) |
| 9904 | [haraka exporter](https://github.com/mailprotector/haraka-plugin-prometheus) |
| 9905 | [MongoDB Atlas exporter ](https://github.com/commercetools/mongodbatlas_exporter) |
| 9906 | [ClamAV daemon stats exporter](https://github.com/sergeymakinen/clamav_exporter) |
| 9907 | [Postfix stats exporter](https://github.com/sergeymakinen/postfix_exporter) |
| 9908 | [BorgBase exporter](https://git.sr.ht/~tomleb/borgbase-exporter) |
| 9909 | [Aruba Exporter](https://github.com/slashdoom/aruba_exporter) |
| 9909 | [NetMeter Exporter](https://github.com/ssbostan/netmeter-exporter) |
| 9910 | [anynode Exporter](https://https://github.com/net-brain/AnynodeExporter) |
| 9911 | [Zeek](https://github.com/zeek/zeek) |
| 9912 | [Azure App Secrets monitor](https://github.com/vladvasiliu/azure-app-secrets-monitor) |
| 9913 | [Nginx VTS Exporter](https://github.com/hnlq715/nginx-vts-exporter) |
| 9914 | [Chia Exporter](https://github.com/chia-network/chia-exporter) |
| 9915 | [Powerpal Exporter](https://github.com/aashley/powerpal_exporter) |
| 9916 | [Dependency-Track Exporter](https://github.com/jetstack/dependency-track-exporter) |
| 9917 | [Suricata Exporter](https://github.com/corelight/suricata_exporter) |
| 9918 | [Shelly Plug Exporter](https://github.com/lukassoo/ShellyExporters) |
| 9919 | [zedhook](https://github.com/mdlayher/zedhook) |
| 9920 | [ddwrt-collector](https://github.com/camelusferus/ddwrt_collector) |
| 9921 | [Hasura Exporter](https://github.com/zolamk/hasura-exporter) |
| 9922 | [samba_exporter](https://github.com/imker25/samba_exporter) |
| 9923 | [YOURLS exporter](https://github.com/just1not2/prometheus-exporter-yourls) |
| 9924 | [Systemd Resolved Exporter](https://github.com/egmc/systemd_resolved_exporter) |
| 9925 | [Statuspage exporter](https://github.com/vladvasiliu/statuspage-exporter) |
| 9926 | [Ceph exporter](https://github.com/ceph/ceph/tree/feature-exporter) |
| 9927 | [Nagios exporter](https://github.com/wbollock/nagios_exporter) |
| 9928 | [bpftrace exporter](https://github.com/andreasgerstmayr/bpftrace_exporter) |
| 9929 | [ThirdAI exporter](https://github.com/ThirdAILabs/Demos) |
| 9930 | [OpenROADM NETCONF Exporter WIP](https://github.com/utdal/openroadm_exporter) |
| 9931 | [VSCode Exporter](https://github.com/guicaulada/vscode-exporter) |
| 9932 | [Tezos Node Exporter](https://gitlab.com/tezos/tezos) |
| 9933 | [Patroni Exporter](https://github.com/gopaytech/patroni_exporter) |
| 9934 | [Zyxel GS1200 Exporter](https://github.com/robinelfrink/gs1200-exporter) |
| 9935 | [Onionprobe](https://gitlab.torproject.org/tpo/onion-services/onionprobe) |
| 9936 | [LiteSpeed Ingress Controller](https://github.com/litespeedtech/helm-chart/tree/main/helm-chart-sources/ls-k8s-webadc) |
| 9937 | [Vault Assessment Prometheus Exporter](https://github.com/tomtom-international/vault-assessment-prometheus-exporter) |
| 9938 | [Hitron CGNV4 exporter](https://github.com/yrro/hitron-exporter) |
| 9939 | [IBM Z CEX Device Plugin Prometheus Exporter](https://github.com/ibm-s390-cloud/k8s-cex-dev-plugin) |
| 9940 | [minecraft-prometheus-exporter](https://github.com/sladkoff/minecraft-prometheus-exporter) |
| 9941 | [huawei-lte-exporter](https://github.com/herbetom/huawei-lte-exporter) |
| 9942 | DRBD exporter via [drbd-reactor](https://github.com/LINBIT/drbd-reactor) |
| 9943 | [FileStat Exporter](https://github.com/michael-doubez/filestat_exporter) |
| 9944 | [NFSv4 server exporter](https://github.com/Gandi/prometheus-linux-nfsdv4-exporter) |
| 9945 | [jbod - Generic storage enclosure tool](https://github.com/Gandi/jbod-rs) |
| 9946 | [Shelly 3EM Exporter](https://github.com/lukassoo/ShellyExporters) |
| 9947 | [Emporia Smart Devices Exporter](https://github.com/sbates130272/emvue-exporter) |
| 9948 | [nextdns-exporter](https://github.com/raylas/nextdns-exporter) |
| 9949 | [TACACS Exporter](https://github.com/devon-mar/tacacs-exporter) |
| 9950 | [Raritan PDU Exporter](https://github.com/psyinfra/prometheus-raritan-pdu-exporter) |
| 9951 | [PVE Node Discovery](https://github.com/gerberprototyping/pve-node-discovery) |
| 9952 | [Chia Price Exporter](https://github.com/stefan-lange/chia-price-exporter) |
| 9953 | [Spacelift Exporter](https://github.com/spacelift-io/prometheus-exporter) |
| 9954 | [CMON Exporter](https://github.com/severalnines/cmon_exporter) |
| 9955 | [Cloudkeeper metrics exporter](https://github.com/someengineering/cloudkeeper/tree/main/ckmetrics) |
| 9956 | [Cloudkeeper worker exporter](https://github.com/someengineering/cloudkeeper/tree/main/ckworker) |
| 9957 | [Solar logging stick exporter](https://gitlab.com/bhavin192/lsx-exporter) |
| 9958 | [HDSentinel Exporter](https://github.com/qusielle/hdsentinel-exporter) |
| 9959 | [Authelia](https://www.authelia.com/reference/guides/metrics/#prometheus) |
| 9960 | [Solanteq SOLAR](https://solanteq.com) |
| 9961 | [Speedify Exporter](https://github.com/willshen/speedify_exporter) |
| 9962 | [Cilium Agent](https://github.com/cilium/cilium) |
| 9963 | [Cilium Operator](https://github.com/cilium/cilium) |
| 9964 | [Cilium Proxy](https://github.com/cilium/proxy) |
| 9965 | [Hubble](https://github.com/cilium/hubble) |
| 9966 | [OpenVAS exporter](https://github.com/ModeClearCode/openvas_exporter) |
| 9967 | [clamscan-exporter](https://github.com/FortnoxAB/clamscan-exporter) |
| 9968 | [vertica-prometheus-exporter](https://github.com/vertica/vertica-prometheus-exporter) |
| 9969 | [poudriere exporter](https://rnd.phryk.net/phryk-evil-mad-sciences-llc/prometheus_poudriere) |
| 9970 | [UnifiedMetrics](https://github.com/Cubxity/UnifiedMetrics) *(0.4.x+)* |
| 9971 | [AMD SMI Exporter](https://github.com/amd/amd_smi_exporter) |
| 9972 | [SRS](https://github.com/ossrs/srs) *(v5.0.67+)* |
| 9973 | [Excel Exporter](https://github.com/MarcusCalidus/excel-exporter) |
| 9974 | [Meilisearch Exporter](https://github.com/scottaglia/meilisearch_exporter) |
| 9975 | [ntpd-rs](https://github.com/pendulum-project/ntpd-rs) and [iowatcher-ng Exporter](https://github.com/sbates130272/iowatcher-ng) |
| 9976 | [Apple Time Machine Exporter](https://github.com/znerol/prometheus-timemachine-exporter) |
| 9977 | [VMware vROps exporter](https://github.com/sapcc/vrops-exporter) |
| 9978 | [gpsd exporter](https://github.com/natesales/gpsd-exporter) |
| 9979 | [sfptpd exporter](https://github.com/natesales/sfptpd-exporter)
| 9979 | [ElastAlert 2](https://github.com/jertel/elastalert2) |
| 9980 | [Login Exporter](https://github.com/uniwue-rz/login_exporter) |
| 9981 | [TP-Link P110 Exporter](https://github.com/ijohanne/prometheus-tplink-p110-exporter) |
| 9982 | [Traefik](https://doc.traefik.io/traefik/) |
| 9983 | [Sia Exporter](https://github.com/tbenz9/sia_exporter) |
| 9984 | [CouchDB exporter](https://github.com/gesellix/couchdb-exporter) |
| 9985 | [BungeeCord Prometheus Exporter](https://github.com/weihao/bungeecord-prometheus-exporter) |
| 9986 | [EOS exporter](https://github.com/cern-eos/eos_exporter) |
| 9987 | [NetApp Solidfire Exporter](https://github.com/mjavier2k/solidfire-exporter) |
| 9988 | [Ping Identity Exporter](https://github.com/mjavier2k/ping-identity-exporter) |
| 9989 | [Google Cloud Status Dashboard exporter](https://github.com/DazWilkin/gcp-status) |
| 9990 | [Wildfly Exporter](https://docs.wildfly.org/18/Admin_Guide.html#MicroProfile_Metrics_SmallRye) |
| 9991 | [AuthLog Exporter](https://github.com/woblerr/authlog_exporter) |
| 9992 | [Lutron QS/Homeworks Exporter](https://github.com/jbarwick/homeworks-service) |
| 9993 | [Sense Energy exporter](https://github.com/ejsuncy/sense_energy_prometheus_exporter) |
| 9994 | [Checkpoint exporter](https://github.com/RespiroConsulting/CheckPointExporter) |
| 9995 | [Disk usage exporter](https://github.com/dundee/disk_usage_exporter) and [NUT exporter](https://github.com/HON95/prometheus-nut-exporter) |
| 9996 | [NVML exporter](https://github.com/oko/nvml-exporter-rs) |
| 9997 | [sockstat exporter](https://github.com/psvmcc/sockstat_exporter) |
| 9998 | [ARM HWCPipe Exporter](https://github.com/ylz-at/arm-hwcpipe-exporter) |
| 9999 | [Exporter exporter](https://github.com/QubitProducts/exporter_exporter) |

**Please look for open ports on this list (Ctrl+F "FREE") before adding a new port. Thanks!**

If you do not have a public repository with working code or you do not intend to immediately begin work on a project, please do not allocate a port.

Add new exporters above. If there's a gap try to fill it, otherwise add 1 to the last entry.

## Exporters outside of the standard port ranges:

| Port | Exporter |
| ---- | -------- |
| 8000 | [CXP (Resource-friendly Docker Container Exporter for Prometheus) +45 Stars](https://github.com/Shayan-Ghani/Container-Exporter)
| 2112 | [Tetragon](https://github.com/cilium/tetragon/)
| 2223 | [Inspektor Gadget](https://github.com/inspektor-gadget/inspektor-gadget)
| 2610 | [security.txt Exporter](https://github.com/digineo/securitytxt-exporter) |
| 3105 | [Solis Exporter](https://github.com/candlerb/solis_exporter)
| 3903 | [mtail](https://github.com/google/mtail) |
| 4040 | [prometheus-nginxlog-exporter](https://github.com/martin-helmich/prometheus-nginxlog-exporter) |
| 5006 | [Neptune Fusion Apex Exporter](https://github.com/dl-romero/neptune_exporter) |
| 5555 | [prometheus-jdbc-exporter](https://github.com/sysco-middleware/prometheus-jdbc-exporter), any Java DB driver |
| 6060 | [Crowdsec Exporter](https://docs.crowdsec.net/Crowdsec/v1/observability/prometheus/)
| 7100 | [Scraparr](https://github.com/thecfu/scraparr) |
| 7300 | [MidoNet agent](https://github.com/midonet/midonet) |
| 7355 | [CS:GO Exporter](https://github.com/kinduff/csgo_exporter) |
| 8765 | [Falco](https://github.com/falcosecurity/falco) |
| 8030 | [DCS Exporter](https://gitlab.com/through-the-inferno/dcs-prometheus-exporter)
| 8080 | [cAdvisor (Container Advisor)](https://github.com/google/cadvisor) / [Traefik](https://docs.traefik.io/observability/metrics/prometheus/) |
| 8082 | [trickster](https://github.com/Comcast/trickster) |
| 8088 | [Fawkes](https://www.fawkesrobotics.org) |
| 8089 | [prom2teams](https://github.com/idealista/prom2teams) |
| 8181 | [UptimeScope](https://github.com/PyraScope/uptime-scope) |
| 8182 | [KeywordScope](https://github.com/PyraScope/keyword-scope) |
| 8292 | [Phabricator webhook for Alertmanager](https://github.com/knyar/phalerts) |
| 8404 | [HA Proxy (v2+)](https://www.haproxy.com/blog/haproxy-exposes-a-prometheus-metrics-endpoint/) |
| 9001 | [freeRouter exporter](http://freerouter.nop.hu/) |
| 9042 | [rds_exporter](https://github.com/percona/rds_exporter) |
| 9043 | [prometheus-rds-exporter](https://github.com/qonto/prometheus-rds-exporter)
| 9045 | [Prometheus Alertecho](https://github.com/observabilitystack/prometheus-alertecho) |
| 9087 | [Telegram bot for Alertmanager](https://github.com/inCaller/prometheus_bot) |
| 9097 | [JIRAlert](https://github.com/alin-sinpalean/jiralert) |
| 9098 | [Sangfor AD](https://github.com/shaxiaozz/sangfor-ad-exporter) |
| 9099 | [SNMP Trapper](https://github.com/chrusty/prometheus_webhook_snmptrapper) |
| 9100 - 9999 | **_see standard port range above!_** |
| 10001 | [justmysocks_exporter](https://github.com/wulabing/justmysocks_exporter) |
| 10002 | [Lemmy](https://github.com/LemmyNet/lemmy) |
| 10003 | [ecowater_prometheus_exporter](https://github.com/ejsuncy/ecowater_prometheus_exporter) |
| 10004 | [openziti_exporter](https://github.com/enthus-it/openziti_exporter) |
| 10005 | [Digicert Exporter](https://github.com/vareversat/digicert_exporter) |
| 10006 | [Qsys Exporter](https://github.com/llamafilm/qsys-plugin-prometheus-exporter) |
| 10007 | [Time of Use Exporter](https://github.com/benclapp/time_of_use_exporter) |
| 10008 | [Ceph NVMe-oF Exporter](https://github.com/ceph/ceph-nvmeof) |
| 10009 | [Shelly Plus Plug Exporter](https://github.com/lukassoo/ShellyExporters) |
| 10010 | [Herpstat SpyderWeb Exporter](https://github.com/jjack/herpstat_spyderweb_exporter) |
| 10011 | [Shelly Pro 3 EM Exporter](https://github.com/lukassoo/ShellyExporters) |
| 10012 | [dmarc_srg_exporter](https://github.com/h3po/prometheus-dmarc_srg_exporter) |
| 10013 | [tilekiln](https://github.com/pnorman/tilekiln)
| 10014 | [Radiator](https://github.com/RavuAlHemio/prometheus-radiator-exporter) |
| 10015 | [Kiwi Warmer Exporter](https://github.com/benclapp/kiwi_warmer_exporter) |
| 10016 | [Twelve Data Exporter](https://github.com/umatare5/twelvedata-exporter) |
| 10017 | [IBM Security Verify Access / Security Access Manager](https://gitlab.com/zeblawson/isva-prometheus-exporter) |
| 10018 | [Repquota disk quota information](https://forge.univ-lyon1.fr/nbgrader/prometheus-repquota-exporter) |
| 10019 | [Proxmox Backup Server Exporter](https://github.com/natrontech/pbs-exporter) |
| 10020 | [Youtube Exporter](https://github.com/coolapso/prometheus-youtube-exporter) |
| 10021 | [pmacct-exporter](https://crates.io/crates/pmacct-prometheus)
| 10022 | [Shelly Plus 1 PM Exporter](https://github.com/lukassoo/ShellyExporters) |
| 10023 | [fishymetrics](https://github.com/Comcast/fishymetrics) BMC metrics via Redfish|
| 10024 | [Shelly Plus PM Mini Exporter](https://github.com/lukassoo/ShellyExporters) |
| 10025 | [Bsky Firehose Exporter](https://github.com/benclapp/bsky_firehose_exporter) |
| 10026 | [mcexport](https://github.com/scrayosnet/mcexport) (Minecraft Probing Exporter) |
| 10027 | [osm2pgsql-replication](https://github.com/openstreetmap/prometheus-exporters/tree/main/exporters/osm2pgsql) (osm2pgsql replication) |
| 10028 | [Shelly EM Exporter](https://github.com/lukassoo/ShellyExporters) |
| 10029 | [rasdaemon Exporter](https://github.com/sanecz/prometheus-rasdaemon-exporter) |
| 10030 | [dcexport](https://github.com/scrayosnet/dcexport) (Discord Guild Exporter) |
| 10031 | [OpenCTI Exporter](https://github.com/weisshorn-cyd/opencti_exporter) |
| 10032 | [Self Service Portal Exporter](https://github.com/freefd/ssp-exporter) |
| 10033 | [ioping prober](https://github.com/dalees/ioping_prober) |
| 10034 | [Control D Exporter](https://github.com/umatare5/controld-exporter) |
| 10035 | [ICMP Exporter](https://github.com/SidingsMedia/icmp_exporter) |
| 10036 | [Shelly Pro EM Exporter](https://github.com/lukassoo/ShellyExporters) |
| 10037 | [Shelly Pro 4PM Exporter](https://github.com/lukassoo/ShellyExporters) |
| 10038 | [Juniper Mist Exporter](https://github.com/gregwight/mistexporter) |
| 10039 | [Cisco Catalyst 9800 Wireless Controller Exporter](https://github.com/umatare5/cisco-wnc-exporter) |
| 10040 | [usbmon Exporter](https://github.com/holesch/usbmon-exporter) |
| 10041 | [User Sessions Exporter](https://github.com/paragm/user_session_exporter) |
| 10042 | [Topology Discovery Exporter](https://github.com/paragm/topology_discovery_exporter) |
| 10043 | [DFIR-IRIS Exporter](https://github.com/monjiapawne/iris_exporter) |
| 10044 | [ARRIS CM3500B CE (EuroDOCSIS 3.0 / DOCSIS 3.1) cable modem Exporter](https://github.com/shift/cm3500-b-ce-exporter) |
| 10045 | [Garmin Connect Exporter](https://github.com/barnes-c/garmin_exporter/) |
| 10046 | Dirigera: [Go](https://github.com/rtoma/dirigera-prometheus-exporter), [Python](https://github.com/leoxiong/dirigera-exporter) |
| 10047 | [sip-exporter](https://github.com/aibudaevv/sip-exporter) |
| 10048 | [omni_exporter (Sidero - Talos cluster mgmt)](https://github.com/siderolabs/omni_exporter) |
| 10049 | [dbx DriveRack PA2 Exporter](https://github.com/TilmannF/pa2_exporter) |
| 10050 | Puppet Data Connector (WIP / @albatrossflavour) |
| 10051 | Puppet Data Connector mTLS (WIP / @albatrossflavour) |
| 10052 | [Ubuntu Pro Updates Exporter](https://github.com/basecamp/ubuntu_pro_updates_exporter)
| 10053 | [xFlow Exporter](https://github.com/umatare5/xflow-exporter) (IPFIX/Netflow/sFlow) |
| 10054 | [Sharkey Exporter](https://github.com/SiteRelEnby/sharkey-prometheus-exporter/) (Sharkey/Misskey) |
| 10055 | [NerdQaxe++ Exporter](https://github.com/TheoBrigitte/nerdqaxe-exporter) |
| 10056 | [WatchFor Exporter](https://github.com/watchfor-io/prometheus-exporter) |
| 10057 | [Hush exporter](https://github.com/hushsecurity/hush-exporter) |
| 10058 | [zpool-status-exporter](https://github.com/cdf-eagles/zpool-status-exporter) (ZFS pools, vdevs, ARC, SMART) |
| 10059 | [BackupDrill exporter](https://github.com/backupdrill/cli) (Supabase backups and restore drills) |
| 10060 | [mssql-exporter](https://github.com/viniciussouzao/mssql-exporter) (Microsoft SQL Server) |
| 10061 | [ros2_pulse exporter (pulse-export)](https://github.com/TanayK07/ros2_pulse) (ROS 2 topic rates) |
| 10062 | [Metric Usage Exporter](https://github.com/parthivrmenon/metric_usage_exporter)|
| 10063 | [flop-watch](https://github.com/tarikcaykara/flop-watch) (FLOP Network RPC, finality and faucet health) |
| 10064 | [Technitium DNS exporter](https://github.com/ishuar/technitium_exporter) |
| 10065 | [Qualcomm board exporter](https://github.com/robertvandervoort/qcom-prom-exporter) (Hexagon NPU, Adreno GPU, thermal, board power) |
| 10066 | [StashApp exporter](https://github.com/evolite/stashapp-prometheus-exporter) ([Stash](https://stashapp.cc) media library stats) |
| 10080 | UNALLOCATED (To avoid collision with [Amanda](https://www.amanda.org/) and [blocked by web browsers](https://github.com/whatwg/fetch/pull/1214)
| 10066 | [StashApp exporter](https://github.com/evolite/stashapp-prometheus-exporter) ([Stash](https://stashapp.cc) media library stats) |
| 10100 | [aws_quota_exporter](https://github.com/emylincon/aws_quota_exporter) |
| 10101 | [Prometheus Android Exporter](https://github.com/birdthedeveloper/prometheus-android-exporter) |
| 10111 | [Znuny Exporter](https://github.com/znuny/Znuny-PrometheusExporter) |
| 10112 | [Oxidized Exporter](https://github.com/akquinet/oxidized-exporter) |
| 10192 | [nvme_logpage_exporter](https://github.com/ristir/nvme-logpage-exporter) |
| 10200 | [Hardware Observer Operator](https://github.com/canonical/hardware-observer-operator/) |
| 10201 | [Hangfire exporter](https://github.com/rovnik/hangfire-exporter/) |
| 10998 | [E3DC Power Management System Exporter](https://github.com/MatrixCrawler/E3DC-Prometheus-Exporter)
| 10999 | [Revocation Exporter](https://github.com/lindhor/revocation-exporter)
| 11000 | [F5 BIG-IP Exporter](https://github.com/Haameed/f5_bigip_exporter)
| 11111 | [Foreman Exporter](https://github.com/fgouteroux/foreman_exporter) |
| 11112 | [Threshold Exporter](https://github.com/fgouteroux/threshold_exporter) |
| 12000 | [dptech_exporter](https://github.com/dptech-dev/dptech_exporter) |
| 12345 | [journald-exporter](https://github.com/dead-claudia/journald-exporter) |
| 15692 | [rabbitmq_prometheus](https://github.com/rabbitmq/rabbitmq-server/tree/master/deps/rabbitmq_prometheus) |
| 15353 | [dns_exporter](https://github.com/tykling/dns_exporter) |
| 15693 | [silverpeak-prometheus](https://github.com/ipHeaders/silverpeak-prometheus) |
| 16995 | [Storidge exporter](https://github.com/Storidge/cio-user-docs/blob/master/integrations/prometheus.md) |
| 17871 | [qBittorrent Exporter](https://github.com/caseyscarborough/qbittorrent-exporter) |
| 18899 | [Solana Wallet Exporter](https://github.com/solbound-dev/solana_wallet_exporter) |
| 19091 | [Transmission Exporter](https://github.com/metalmatze/transmission-exporter) |
| 19309 | [Mail TLSA Check Exporter](https://github.com/ietf-tools/mail-tlsa-check-exporter) |
| 19500 | [Medusa Exporter for Apache Cassandra](https://github.com/woblerr/medusa_exporter) |
| 19854 | [gpbackup Exporter](https://github.com/woblerr/gpbackup_exporter)
| 19999 | [Netdata](https://github.com/firehol/netdata) |
| 24231 | [Fluent Plugin for Prometheus](https://github.com/kazegusuri/fluent-plugin-prometheus) |
| 28272 | [Nagios Check Exporter](https://github.com/AlexanderBeyn/nagios_check_exporter) |
| 29091 | [Simple Transmission Exporter](https://github.com/sandrotosi/simple-transmission-exporter)
| 30042 | [Prefect2 Prometheus Exporter](https://github.com/pathfinder177/prefect2-prometheus-exporter)
| 31337 | [LimaCharlie Prometheus Exporter](https://github.com/ReconInfoSec/prometheus_lcexporter) |
| 36123 | [Homebridge Prometheus Exporter](https://github.com/lstrojny/homebridge-prometheus-exporter)
| 36333 | [Prometheus Weathermen](https://github.com/lstrojny/prometheus-weathermen)
| 39100 | [Open Telekom Cloud Prometheus Exporter](https://github.com/iits-consulting/otc-prometheus-exporter) |
| 42004 | [ProxySQL exporter](https://github.com/percona/proxysql_exporter) |
| 44322 | [Performance Co-Pilot exporter](https://man7.org/linux/man-pages/man3/pmwebapi.3.html) |
| 44323 | [PCP exporter](https://github.com/performancecopilot/pcp/blob/master/man/man3/pmwebapi.3) |
| 61091 | [DCOS exporter](https://docs.d2iq.com/mesosphere/dcos/1.13/metrics/) |
