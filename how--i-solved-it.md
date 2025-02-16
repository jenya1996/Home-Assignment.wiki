## 1st step
i got the docker image and inspected it.
i saw that there is 3 commands/layers:
```
VOLUME [/home/tdt]
WORKDIR /home/tdt
ENTRYPOINT ["/home/tdt/entrypoint.sh"]
```

so I knew where to start to look for files.

## 2nd step
i ran the command: ```docker run --name workCTF -p 8080:8080 dshaal161/securityinfra```
and got the next an error:  
```
bash: cannot set terminal process group (-1): Inappropriate ioctl for device
bash: no job control in this shell
LOG_FILE_DIR is missing from env
```
and i ran the next 2 commands:
```
docker rm workCTF
docker run --name workCTF -p 8080:8080 -e LOG_FILE_DIR=/home dshaal161/securityinfra
```
![image](https://github.com/user-attachments/assets/d019af94-f2e0-4246-845f-01fa7a276324)
## 3rd step

I checked the volume and saw the file `webapp.py` and opened it.  
first I noticed the 
```python
@app.post("execute")
```
and I tried to send POST request using **postman** : `localhost:8080/execute`  
and I got `{"result": false}`, so I continue to explore the `webapp.py` file.
![image](https://github.com/user-attachments/assets/0c5d8b16-d5f3-4c64-b160-acbcabd18435)
![image](https://github.com/user-attachments/assets/39f922a7-6fd4-4313-b5ea-44cb10681af5)

## 4th step
the I checked again the `webapp.py` file, and saw the file log and path to the file (that was funny).   
I open the terminal using the next command: ` docker exec -it workCTF /bin/bash` and looked for the `log.log` file.  

```py
log_file_path = os.path.join(log_file_dir, *"path-to-the-log-file", "log.log")
os.makedirs(os.path.dirname(log_file_path), exist_ok=True)
logging.basicConfig(filename=log_file_path, level=logging.INFO, format='%(asctime)s - %(message)s')
logger = logging.getLogger(__name__)

commands = [
    "echo 'Starting process'",
    "mkdir /tmp/test-dir",
    "touch /tmp/test-dir/file1.txt",
    "ls -lah /tmp/test-dir",
    "rm -rf /tmp/test-dir",
    "mkdir /tmp/test-dir",
    "touch /tmp/test-dir/file1.txt",
    "echo H >> /tmp/test-dir/file1.txt",
    "echo E >> /tmp/test-dir/file1.txt",
    "echo L >> /tmp/test-dir/file1.txt",
    "echo L >> /tmp/test-dir/file1.txt",
    "echo O >> /tmp/test-dir/file1.txt",
    "cat /tmp/test-dir/file.txt"
]


def exec_command(command):
    result = subprocess.run(["bash", "-c", command], capture_output=True, text=True)
    rc = result.returncode
    stdout = result.stdout.replace("\n\n", "\n")
    stderr = result.stderr.replace("\n\n", "\n")
    return stdout, stderr, rc


def generate_log():
    for c in commands:
        time.sleep(random.randint(1, 5))
        logger.info(f"Executing '{c}'")
        stdout, stderr, rc = exec_command(c)
        logger.info(f"RC: '{rc}'")
        logger.info(f"OUTPUT: \n{stdout if stdout else stderr if stderr else None}")
        if rc != 0:
            return False
    return True
```











