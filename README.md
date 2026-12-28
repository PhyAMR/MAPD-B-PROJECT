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

curl -fL "https://archive.apache.org/dist/spark/spark-${spark_version}/spark-${spark_version}-bin-hadoop${hadoop_version}.tgz" -o spark.tgz
tar -xf spark.tgz
sudo mv "spark-${spark_version}-bin-hadoop${hadoop_version}" /usr/local/spark
rm spark.tgz

{
  echo "export SPARK_HOME=/usr/local/spark"
  echo 'export PATH="$PATH:$SPARK_HOME/bin:$SPARK_HOME/sbin"'
} >> ~/.bashrc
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
```


If the master is not available use:

```bash
source ~/pyvenv/bin/activate
python3 -c '
from pyspark.sql import SparkSession
spark = SparkSession.builder.master("local[4]").appName("Test").getOrCreate()
print("Count:", spark.sparkContext.parallelize(range(10_000)).count())
spark.stop()
'
```

This way you can check the spark installation
---

## Repository Structure

```text
├── README.md                 # Cluster setup instructions and team workflow
├── requirements.txt          # Python dependencies (numpy, scikit-learn, pandas, matplotlib, etc.)
├── src/
│   ├── data_loader.py        # Loads, cleans, and partitions the dataset
│   ├── algorithm.py          # Custom distributed algorithm implementation (no Spark MLlib)
│   └── benchmark.py          # Runs timing tests across partitions & executors, saves CSV
├── notebooks/
│   ├── exploration.ipynb     # Prototyping and sanity checks on a small local dataset
│   └── results_analysis.ipynb # Loads results/benchmarks.csv and generates final plots
└── results/
    └── benchmarks.csv        # Benchmark output generated on the CloudVeneto cluster
```

### What each file and folder is for

* **`requirements.txt`** — Lists the Python packages needed so everyone runs the same environment.
* **`src/data_loader.py`** — Handles downloading/loading, filtering, and preparing the dataset (e.g., from Scikit-learn or Kaggle) and controlling how it is partitioned.
* **`src/algorithm.py`** — Contains our custom distributed implementation of the algorithm (built with PySpark primitives—without using pre-built MLlib functions). Do **not** hardcode `.master(...)` in this file.
* **`src/benchmark.py`** — Automates performance tests by running the algorithm across different numbers of **dataset partitions** and **executors/cores**, recording execution times into `results/benchmarks.csv`.
* **`notebooks/exploration.ipynb`** — Sandbox for quick local prototyping and checking results on a small sample.
* **`notebooks/results_analysis.ipynb`** — Reads `results/benchmarks.csv` and produces the final charts and speedup analysis for our submission and presentation.
* **`results/`** — Stores the generated benchmark CSV files and exported plots.

---

## How We Work (VS Code on VM & Git Workflow)

Since we have the VM connected via **VS Code (Remote-SSH)**, we edit files and run notebooks directly on the VM inside our already-configured environment (`~/pyvenv`, Spark 4.1.1, Java 17). No local Spark or Docker setup is required.

### 1. Start your session (always pull first)
Before editing any file or opening `exploration.ipynb`, open the VS Code terminal and get the latest changes from GitHub:

```bash
cd ~/YOUR_REPO
git pull origin main
source ~/pyvenv/bin/activate
```

### 2. Edit and test in `notebooks/exploration.ipynb`
* Open `notebooks/exploration.ipynb` directly in VS Code and select the **`~/pyvenv`** kernel.
* Prototype and test your code interactively.
* Since `.ipynb` files are difficult to merge in Git, **avoid editing `exploration.ipynb` at the same time as another teammate**.
* When you finish testing, run `spark.stop()` in the notebook so memory and cores are freed for the next person.

### 3. Move final code into `src/` `.py` files
Once a function works properly in `exploration.ipynb`, move it into the corresponding Python module (`src/data_loader.py` or `src/algorithm.py`). That way we can run reproducible benchmarks across different partition and executor counts using `spark-submit`:

```bash
spark-submit \
  --master spark://master:7077 \
  --py-files src/data_loader.py,src/algorithm.py \
  src/benchmark.py
```

Same as before, if the master is no available we can test the code with:

```bash
spark-submit \
  --master local[4] \
  --py-files src/data_loader.py,src/algorithm.py \
  src/benchmark.py
```



### 4. Save and push your changes when done
Whenever you finish a work session, commit and push your work right away so the next teammate starts from the latest version:

```bash
git add .
git commit -m "Short description of what you added or fixed"
git push origin main
```

### 5. Stop the cluster when finished (Master node only)
Closing VS Code or stopping the Spark session does not stop the Spark cluster processes. When the group is done for the day, run from the **Master VM**:

```bash
cd $SPARK_HOME
./sbin/stop-all.sh
```
