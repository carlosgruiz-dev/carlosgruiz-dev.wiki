## Encode and decode files with base64

```bash
$ base64 filename > outputfile
```

```bash
$ base64 --decode filename > outputfile
```

## Clone existing KVM virtual machine

```bash
# virt-clone --original {Domain-Vm-Name-Here} --name {New-Domain-Vm-Name-Here}
```

[source](https://www.cyberciti.biz/faq/how-to-clone-existing-kvm-virtual-machine-images-on-linux/)

## Get docker container's IP address from the host

```bash
docker inspect -f '{{range.NetworkSettings.Networks}}{{.IPAddress}}{{end}}' container_name_or_id
```

[source](https://stackoverflow.com/a/20686101)

## Run postgres client using a docker container

```bash
# connect to an external database
docker run -it postgres:_tag_ psql -h _host_ -U _user_ -d _database_

# connect to a database in a container
docker run -it --network _some-network_ postgres:_tag_ psql -h _host_ -U _user_ -d _database_
```
