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
and I got `{"result": false}`, so I continue to explore the `webapp.py` file 

![image](https://github.com/user-attachments/assets/0c5d8b16-d5f3-4c64-b160-acbcabd18435)
![image](https://github.com/user-attachments/assets/39f922a7-6fd4-4313-b5ea-44cb10681af5)











