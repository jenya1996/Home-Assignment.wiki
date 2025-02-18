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
```
![image](https://github.com/user-attachments/assets/052417ed-9437-4e52-b298-23074733265d)

next I `cat p/a/t/h/-/t/o/-/t/h/e/-/l/o/g/-/f/i/l/e/log.log`

![image](https://github.com/user-attachments/assets/6b1b8e1e-bc99-469f-bcc7-5d92a536fb94)

I saw that there is that all the commands where executed properly except the last one:
```
2025-02-16 15:05:17,359 - Executing 'cat /tmp/test-dir/file.txt'
2025-02-16 15:05:17,361 - RC: '1'
2025-02-16 15:05:17,361 - OUTPUT:
cat: /tmp/test-dir/file.txt: No such file or directory
```
It took a second look at the `webapp.py`, and me a moment to see the problem: 
 - in the commands list that it was miss spelled: `"cat /tmp/test-dir/file.txt"`
so I open the **docker desktop** and in the volume modified the file to be: `"cat /tmp/test-dir/file1.txt"`

![image](https://github.com/user-attachments/assets/f251a5cd-4e1d-4cb1-82b8-68010cee4402)

- I rerun the POST request in the **postman**  
- Got new error at the `'mkdir /tmp/test-dir'`  
- I remove the file using `'rm -rf /tmp/test-dir'`  
- I rerun the POST request in the **postman**  
- Got the error at the `'cat /tmp/test-dir/file.txt'`  
- I remove the file using `'rm -rf /tmp/test-dir'`  
- I restarted the docker container because I needed to updated the changed in the `webapp.py`.   
- and I got my `{"result": true}`

![image](https://github.com/user-attachments/assets/caaadb60-8062-4873-9349-14250070d0d1)

## 5th step
 - I sent again the POST request (I didn't used `'rm -rf /tmp/test-dir'` to test if i need to delete the file) just to double check and got the `{"result": false}`
 - I decided to add `'rm -rf /tmp/test-dir'` to the file so it will delete the file before trying to make it.

![image](https://github.com/user-attachments/assets/2d408f0f-1099-4a9f-80df-27c693b56caf)

 - I restarted the docker container and sent twice POST request to double check that there is no error.

## 6th step

 - I used the `docker cp workCTF:home/tdt .` command to copy the files to my folder
 - Ran `docker build -t solved_ctf .` and got an error on at about the image
 - replace the `FROM docker-io.art.code.pan.run/python:3.11-slim` with FROM python:3.11-slim` 
 - Removed the `VOLUME /home/tdt`
 - Added `LOG_FILE_DIR = /home/tdt/logs`
 - commentted the line `# time.sleep(random.randint(1, 5))`
 - Ran again `docker build -t solved_ctf .`
 - Ran `docker build -t solved_ctf .`
 - Ran `docker run --name solvedCTF -p 8080:8080 solved_ctf`, for test purposes
 - create new image so i can upload the the docker image to the [DockerHub](https://hub.docker.com/r/teranitos/solved_ctf)

## 7th step

After little play and change of the original `webapp.py`, I did a little more readable log format.


