# Week1


## Build and execute PD
```bash
# Building
git clone https://pingcap.com/blog-cn/tidb-source-code-reading-2/
make


# Running
./bin/pd-server \
  --name=pd1 \
  --data-dir=pd1 \
  --client-urls="http://127.0.0.1:2379" \
  --peer-urls="http://127.0.0.1:2380" \
  --initial-cluster="pd1=http://127.0.0.1:2380" \
  --log-file=pd1.log &
```


## Build and execute titv

- Dependency
	+ install rustup
	+ install cmake
	+ increase the maximum number of file description
	```
	sudo launchctl limit maxfiles 85000 200000 
	```


- Compile
```
make build
```

- execute, launch 3 instances
```bash
./target/debug/tikv-server \
  --pd-endpoints="127.0.0.1:2379" \
  --addr="127.0.0.1:20160" \
  --data-dir=tikv1 \
  --log-file=tikv1.log &
./target/debug/tikv-server \
  --pd-endpoints="127.0.0.1:2379" \
  --addr="127.0.0.1:20161" \
  --data-dir=tikv2 \
  --log-file=tikv2.log &
./target/debug/tikv-server \
  --pd-endpoints="127.0.0.1:2379" \
  --addr="127.0.0.1:20162" \
  --data-dir=tikv3 \
  --log-file=tikv3.log &
```	

- Reference
	+ [build](https://github.com/tikv/tikv/blob/master/CONTRIBUTING.md)
	+ [running](https://github.com/tikv/tikv/blob/master/docs/how-to/deploy/using-binary.md)

## Verify pd and tikv works good
```
.${pd-home}/pd-ctl store -u http://127.0.0.1:2379
```


- referece
	+ [Install and Deploy TiKV Using Binary Files](https://github.com/tikv/tikv/blob/master/docs/how-to/deploy/using-binary.md)

## Build and execute tidb

### Compile
- install mysql
- `make server`

### Execute
```
./bin/tidb-server \
  --store=tikv \
  --path="127.0.0.1:2379" \
  --log-file=tidb1.log &
```


## Mysql
```
mysql --host 127.0.0.1 --port 4000 -u root
```


## Modify source code
- add the log when the tidb dispatch the query
```golang
 func (cc *clientConn) handleQuery(ctx context.Context, sql string) (err error) {
+       logutil.Logger(ctx).Info("hello transaction")
```