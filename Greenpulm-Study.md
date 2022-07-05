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


#### gpdb::GetAggIntermediateResultType
- get_agg_transtype

参考:
- https://www.postgresql.org/docs/11/catalog-pg-aggregate.html

### Documents
 - https://docs.microsoft.com/en-us/sql/tools/dta/tutorial-database-engine-tuning-advisor?view=sql-server-ver15
 - Inside the SQL server Optimizer
 - Vertica: https://www.vertica.com/docs/9.2.x/HTML/Content/Authoring/AnalyzingData/AggregatedData/ExpressionsAggregateData.htm?tocpath=Analyzing%20Data%7CData%20Aggregation%7CPre-Aggregating%20Data%20in%20Projections%7CAggregating%20Data%20Through%20Expressions%7C_____0