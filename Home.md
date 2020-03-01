ConfigMap is an important topic and we must remember yaml snippet to load data into pods 

### _Tips 1: Load specific configMap value as env variable_

> **Notes:**
> Determine from scenario if you need to load specific or all values from a configMap; based on which you know  
specific value = pod.spec.containers.env  
all values = pod.spec.containers.envFrom 

<details><summary>kubectl explain pod.spec.containers.env --recursive </summary>
<p>

![](https://danishshrawcontent.s3.us-east-2.amazonaws.com/env-recursive.png)

</p>
</details>

<details><summary>show</summary>
<p>

***
pod.spec.containers
***

```yaml
env:
      - name: OPTION
        valueFrom:
              configMapKeyRef:
                     name: options             
                     key: var5
```

</p>
</details>

### _Tips 2: Load complete values of configMap as env variables_

<details><summary>show</summary>
<p>

***
pod.spec.containers
***

```yaml
envFrom:
  -  configMapRef:
          name: anotherone
```

</p>
</details>

### _Tips 3: Mount specific secret key as env variable_

<details><summary>show</summary>
<p>

***
pod.spec.containers
***

```yaml
env: 
    - name: USERNAME
      valueFrom:
         secretKeyRef: 
             name: mysecret2 
             key: username
```

</p>
</details>

### _Tips 4: Load complete values of secret as env variables_

<details><summary>show</summary>
<p>

***
pod.spec.containers
***

```yaml
envFrom:
   -  secretRef:
         name: anotherone
```

</p>
</details>

### _Tips 5: Mount configMap as volume_

<details><summary>Show</summary>
<p>

***
pod.spec
***

```yaml
volumes: 
  - name: myvolume 
    configMap:
      name: cmvolume 

```

***
pod.spec.containers
***

```yaml
volumeMounts: 
   - name: myvolume 
     mountPath: /etc/lala 

```
</p>
</details>

### _Tips 6: Mount secret as volume_

<details><summary>Show</summary>
<p>

***
pod.spec
***

```yaml
volumes: 
   - name: foo 
     secret: 
         secretName: mysecret2
```

***
pod.spec.containers
***

```yaml
volumeMounts: 
      - name: foo
        mountPath: /etc/foo
```
</p>
</details>

### _Tips 7: Mount emptyDir as volume_

<details><summary>Show</summary>
<p>

***
pod.spec
***
```yaml
volumes:
  - name: my-emptydir
    emptyDir: {}
```
***
pod.spec.containers
***
```yaml
volumeMounts:
    - mountPath: /tmp/storage
      name: my-emptydir
```
</p>
</details>

### _Tips 8: Mount ALL (configMap, secret, emptyDir, persistentVolumeClaim) as volume_

<details><summary>Show</summary>
<p>

***
pod.spec
***

```yaml
volumes: 
  - name: emptydir
    emptyDir: {}
  - name: myconfigmap-vol
    configmap:
         name: cmvolume
  - name: mysecret-vol
    secret:
        secretName: mysecret   
  - name: my-pvc-vol
    persistentVolumeClaim:
        claimName: my-pvc

```
***
pod.spec.containers
***
```yaml
volumeMount:
    - name: emptydir
      mountPath: /etc/edir
    - name: myconfigmap-vol
      mountPath: /etc/cm
    - name: mysecret-vol
      mountPath: /etc/sec
    - name: my-pvc-vol
      mountPath: /etc/pvc

```
</p>
</details>

### _Tips 9: Run as a user using SecurityContext at pod level_

<details><summary>Show</summary>
<p>

***
pod.spec
***

```yaml
securityContext:
      runAsUser: 101
```
</p>
</details>

### _Tips 10: Run as a user using SecurityContext at container level_

<details><summary>Show</summary>
<p>

***
pod.spec.containers
***

```yaml
securityContext:
      runAsUser: 101
```
</p>
</details>

### _Tips 11: Set capabilities along with security context_
> **Notes:**
> capabilities can be set only inside containers

<details><summary>Show</summary>
<p>

***
pod.spec.containers
***

```yaml
securityContext: 
      capabilities:
             add: ["NET_ADMIN", "SYS_TIME"]
```
</p>
</details>

