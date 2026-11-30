---
* no postgresql.conf do master
	* listen_addresses = '*'
	* wal_level = hot_standby
	* max_wal_senders = 3 # Set the maximum number of concurrent connections from the standby servers.
	* checkpoint_segments = 32 (mudou para wal_size)
	* wal_keep_segments = 128 #não precisa de tantos se estiver usando slots
	* max_replication_slots = 1
	* synchronous_standby_names = 'psqlb'
* no pg_hba.conf do master
	* host all all 192.168.122.139/32 trust
	* host replication replication 192.168.122.139/32 trust
* reiniciar o postgresql do master
* ainda no master
	* CREATE ROLE replication WITH REPLICATION LOGIN;
	* SELECT * FROM pg_create_physical_replication_slot('chocolate');
* parar postgresql no slave
* no postgresq.conf do slave
	* listen_addresses = '*'
	* hot_standby = on
	* ~~max_standby_archive_delay = -1~~
	* ~~max_standby_streaming_delay = -1~~
* recovery.conf no slave
	* standby_mode = 'on'
	* primary_conninfo = 'host=192.168.122.174 user=replication application_name = psqlb'
	* primary_slot_name = 'chocolate'
* chown postgres. recovery.conf
* chmod 600 recovery.conf
* yum -y install rsync
* no Master
	* ssh-keygen
	* ssh-copy-id root@192.168.122.139
	* yum -y install rsync
	* psql -U postgres
		* select pg_start_backup('clone',true);
	* rsync -av --progress --exclude pg_xlog --exclude postgresql.conf --exclude postgresql.pid --exclude pg_log /var/lib/pgsql/9.4/data/\* 192.168.122.139:/var/lib/pgsql/9.4/data/
	* psql -U postgres
		* select pg_stop_backup();
	* rsync -av /var/lib/pgsql/9.4/data/pg_xlog 192.168.122.139:/var/lib/pgsql/9.4/data/
* inicia Slave
* ps ax para acompanhar a replicação
* SELECT * FROM pg_stat_replication;

* If you really do lose your last standby server then you should disable synchronous_standby_names and reload the configuration file on the primary server.
* ~~select pg_xlog_replay_pause();~~
* ~~select pg_xlog_replay_resume();~~
* ~~select pg_is_xlog_replay_paused();~~
* Para alterar qqer coisa no slave:
	* /etc/init.d/postgresql-9.4 promote # Aqui tem que estar assíncrono (comentar synchronous_standby_names e reload) senão pára tudo.
	* isso vai parar a replicação (os 2 serão master)
* para reativar a replicação
	* no slave
		* /etc/init.d/postgresql-9.4 stop
		* mv recovery.done recovery.conf
	* no master
		* psql -U postgres -c "select pg_start_backup('clone',true);"
		* rsync -av --progress --exclude pg_xlog --exclude pg_replslot --exclude postgresql.conf --exclude postgresql.pid --exclude pg_log /var/lib/pgsql/9.4/data/\* 192.168.122.139:/var/lib/pgsql/9.4/data/
		* psql -U postgres -c "select pg_stop_backup();"
		* rsync -av /var/lib/pgsql/9.4/data/pg_xlog 192.168.122.139:/var/lib/pgsql/9.4/data/
	* iniciar slave
	* descomentar synchronous_standby_names no master
	* SELECT \* FROM pg_stat_replication;

\# Atualização PostgreSQL
yum install <https://download.postgresql.org/pub/repos/yum/9.3/redhat/rhel-6-x86_64/pgdg-centos93-9.3-3.noarch.rpm>
yum install postgresql93 postgresql93-contrib postgresql93-libs postgresql93-server
/etc/init.d/postgresql-9.3 initdb
chkconfig postgresql-9.0 off
chkconfig postgresql-9.3 on
/etc/init.d/postgresql-9.3 stop
/etc/init.d/postgresql-9.0 stop
\## Só no master
su - postgres -c "/usr/pgsql-9.3/bin/pg_upgrade -k -v -b /usr/pgsql-9.0/bin/ -B /usr/pgsql-9.3/bin/ -d /var/lib/pgsql/9.0/data/ -D /var/lib/pgsql/9.3/data/"
\## No master
\# copiar chaves ssh do slave pro master e master pra slave
\# copiar postgresql.conf, recovery.done e pg_hba.conf para HA no master
mv /var/lib/pgsql/9.3/data/recovery.conf /var/lib/pgsql/9.3/data/recovery.done
/etc/init.d/postgresql-9.3 start
psql -U postgres -c "CREATE ROLE replication WITH REPLICATION LOGIN"
su - postgres -c /var/lib/pgsql/analyze_new_cluster.sh
yum remove postgresql90-libs -y
/var/lib/pgsql/delete_old_cluster.sh
\## No slave
\# copiar postgresql.conf, recovery.conf e failover.sh no slave.
/usr/local/sbin/emparelha.sh
yum remove postgresql90-libs -y
\# Para acompanhar no master
psql -U postgres -tqA -c "select state,sync_state from pg_stat_replication"

* copiar async.sh, emparelha.sh, promote.sh, sync.sh para as duas máquinas
* verificar o ip em emparelha.sh e recovery.conf/done para que aponte para o outro servidor
* Certificar-se de que somente um dos arquivos recovery existam em cada servidor

###################################
SITUATION 1 - Master pifou

* Desligar master da rede para garantir que não tenha inconsistências
* no slave, executar promote.sh
* Alterar ip do banco nas estações

SITUATION 2 - Slave pifou

* executar async.sh no master
* após o conserto do slave, executar emparelha.sh no slave

SITUATION 3 - Master foi consertado e vai virar slave

* executa emparelha.sh na máquina que foi consertada
* alterar na documentação qual o master e qual o slave
