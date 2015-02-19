# Introduction

The Apache Hadoop project provides an open-source framework for reliable, scalable, distributed computing. As such, it can be deployed and used in the [Grid 5000 platform](https://www.grid5000.fr/mediawiki/index.php/Grid5000:Home). However, its configuration and management may be sometimes difficult, specially under the dynamic nature of clusters within Grid 5000 reservations. In turn, Execo offers a Python API to manage processes execution. It is well suited for quick and easy creation of reproducible experiments on distributed hosts.

The project presented here is called ```hadoop_g5k``` and provides a layer built on top of Execo that allows to manage Hadoop clusters and prepare reproducible experiments in Hadoop. It offers a set of scripts to be used in command-line interfaces and a Python interface.

# Installation 
As ```hadoop_g5k``` is based on [Execo](http://execo.gforge.inria.fr/doc/latest-stable/), we need to install it with easy_install.
First enable the web proxy with:
```bash
export http_proxy="http://proxy:3128"; export https_proxy="https://proxy:3128"
```
Then install execo
```bash
easy_install --user execo
```
You are ready to install hadoop_g5k using ```setuptools```. Download the sources from the repository and unzip them.

```bash
wget https://github.com/mliroz/hadoop_g5k/archive/master.zip .
unzip master.zip
```

Then you can use the setup script to install hadoop_g5k. Move to the uncompressed directory and execute:

```bash
python setup.py install --user
```

Depending on your Python configuration, the scripts will be installed in a different directory. You may add this directory to the path in order to be able to call them from any directory.

# Hadoop Cluster Management

Hadoop_g5k provides a main Python class, called ```HadoopCluster```, which exposes several useful methods to manage a Hadoop cluster deployed on top of Grid5000. Alternativelly, a command-line script can be used to manage the cluster from the terminal.

Support for newer versions of Hadoop (>= 2.0) is also provided with the class ```HadoopV2Cluster```.

The documentation of the methods of ```HadoopCluster``` and ```HadoopV2Cluster```  and all the related classes can be found in [Docs](http://hadoop-g5k.readthedocs.org/en/latest/hadoop_g5k.html Read the).

## hg5k Script Basic Usage

```hg5k``` is a script that provides a command-line interface to manage a Hadoop cluster. You can list all the possible options by using its help command:

```bash
hg5k -h
```

In the following we show an example of a basic usage workflow of <code class="command">hg5k</code> to execute the <code>mrbench</code> job in a cluster of 4 nodes. More details are given in the following section.

First, we need to reserve a set of nodes with the <code class="command">oarsub</code> command.

```bash
oarsub -I -t allow_classic_ssh -l nodes=4,walltime=2
```

Now, we are ready to create and use a Hadoop cluster. In the most simple way, a Hadoop cluster is created by just providing the set of machines that it will comprise. We can use the environement variable provided by oarsub.

```bash
hg5k --create $OAR_FILE_NODES
```

Next, Hadoop needs to be installed in the nodes of the cluster. We need to provide the binaries of Hadoop as downloaded from the Apache Hadoop project webpage. Here we use a version already stored in several sites of Grid5000.

```bash
hg5k --bootstrap /home/mliroz/public/hadoop-1.2.1.tar.gz
```

Once we have installed Hadoop, we just need to initialize it (which will configure Hadoop depending both on the parameters we specify and the characteristics of the computers of the cluster) and start the servers. We can do both steps in just one command.

```bash
hg5k --initialize --start
```

Now we are ready to execute jobs. We are going to execute the <code>mrbench</code> job, which is included in the specified jar file.

```bash
hg5k --jarjob /home/mliroz/public/hadoop-test-1.2.1.jar mrbench
```

When we are done, we should delete the cluster in order to remove all temporary files created during execution.

```bash
hg5k --delete
```