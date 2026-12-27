# MAPD-B-PROJECT

# Spark Worker (Slave) Node Setup

Follow these steps on your **CloudVeneto VM** (Ubuntu 24.04) to configure it as a worker node for our Apache Spark **4.1.1** cluster.

## Assigned Node Names

| Teammate | Node Name | Internal IP |
| :--- | :--- | :--- |
| **Carlos** | `slave-1` | `<CARLOS_VM_IP>` |
| **Adrián** | `slave-2` | `<ADRIAN_VM_IP>` |
| **Álvaro** | `slave-3` | `<ALVARO_VM_IP>` |

*(Share your VM's internal IP from `hostname -I` with the group so everyone can update `/etc/hosts`.)*

---

## 1. Update the System and Install Java 17

Run the following commands to update Ubuntu and install OpenJDK 17 (headless) along with Java certificates:

```bash
sudo apt update
sudo apt upgrade -y
sudo apt install --no-install-recommends -y \
    "openjdk-17-jre-headless" \
    ca-certificates-java
```

Verify the installation:

```bash
java -version
```

---

## 2. Edit `/etc/hosts`

Add the cluster node mappings so all VMs can reach each other by name instead of raw IP addresses.

```bash
sudo nano /etc/hosts
```

**Do not delete the existing lines.** Append the following at the bottom (replacing the placeholders with the actual internal IPs):

```text
<MASTER_IP> master
<CARLOS_VM_IP> slave-1
<ADRIAN_VM_IP> slave-2
<ALVARO_VM_IP> slave-3
```

Save and exit `nano` (`Ctrl+O`, `Enter`, then `Ctrl+X`).

---

## 3. Authorize the Master Node's SSH Public Key

Append the **Master node's public key** (`.ssh/id_rsa.pub`, shared by the master owner) to your VM's `~/.ssh/authorized_keys` file so the master can start and stop Spark on your node without asking for a password:

```bash
echo "PASTE_MASTER_PUBLIC_KEY_HERE" >> ~/.ssh/authorized_keys
```

*(Alternatively, open `nano ~/.ssh/authorized_keys`, paste the key on a new line at the bottom, and save.)*

---

## 4. Download and Install Apache Spark 4.1.1

Download the Spark 4.1.1 binaries, extract them, move them to `/usr/local/spark`, and configure `SPARK_HOME`:

```bash
spark_version=4.1.1
hadoop_version=3

curl [https://archive.apache.org/dist/spark/spark-$](https://archive.apache.org/dist/spark/spark-$){spark_version}/spark-${spark_version}-bin-hadoop${hadoop_version}.tgz -o spark.tgz

tar -xf spark.tgz

sudo mv spark-${spark_version}-bin-hadoop${hadoop_version} /usr/local/spark

rm spark.tgz

echo "SPARK_HOME=/usr/local/spark" >> ~/.bashrc
echo "export SPARK_HOME" >> ~/.bashrc
source ~/.bashrc
```

Verify:

```bash
echo $SPARK_HOME
```

---

## 5. Add Spark Binaries to `PATH`

Add Spark's `bin` directory to your `PATH` for global command access:

```bash
echo "PATH=\$PATH:\$SPARK_HOME/bin" >> ~/.bashrc
source ~/.bashrc
```

Verify:

```bash
spark-submit --version
```

---

## 6. Set Up Python, Virtual Environment, and `PYTHONPATH`

Install `pip` and `venv`, create the virtual environment, install `notebook` and `py4j`, and configure `PYTHONPATH` for Spark–Python integration:

```bash
sudo apt install -y python3-pip python3-venv

python3 -m venv ~/pyvenv
source ~/pyvenv/bin/activate

python3 -m pip install notebook py4j

echo "PYTHONPATH=\$SPARK_HOME/python/:\$PYTHONPATH" >> ~/.bashrc
echo "PYTHONPATH=\$SPARK_HOME/python/lib/py4j-0.10.9.9-src.zip:\$PYTHONPATH" >> ~/.bashrc
echo "export PYTHONPATH" >> ~/.bashrc
source ~/.bashrc
```

---

## 7. (Optional) Test the Cluster & Stop Your Worker

Once the **Master** has started the cluster (`start-all.sh`), you can verify the connection from your VM:

```bash
source ~/pyvenv/bin/activate
python3 -c '
from pyspark.sql import SparkSession
spark = SparkSession.builder.master("spark://master:7077").appName("Test").getOrCreate()
print("Count:", spark.sparkContext.parallelize(range(10_000)).count())
spark.stop()
'
