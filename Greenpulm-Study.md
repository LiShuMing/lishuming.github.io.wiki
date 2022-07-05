### Install

```
     git clone https://github.com/greenplum-db/gpdb.git
     sudo yum install -y libzstd-devel apr-devel libcurl-devel python3 python3-devel
     sudo pip3 install pgdb psutil pg pygresql
     export C_INCLUDE_PATH=$C_INCLUDE_PATH:/usr/include/libxml2/:/usr/include/apr-1/
     cd gpdb
     ./configure --with-perl --with-python --with-libxml --with-gssapi --enable-orca --prefix=/usr/local/gpdb --enable-debug --disable-gpfdist
     sudo make -j 100
     sudo make install -j 100
     source /usr/local/gpdb/greenplum_path.sh
     make create-demo-cluster
     source gpAux/gpdemo/gpdemo-env.sh
     psql postgres
```