Welcome to the ckad-examTips wiki!


# Tips 1: Proficient in creating configMap and loading config map values / entire configMaps as volumes

# Load specific configMap value as env variable
-----------------------------------------
pod.spec.containers
-----------------------------------------
env:
      - name: OPTION
          valueFrom:
              configMapKeyRef:
                     name: options             
                     key: var5
                     
# Load complete values of configMap as env variables


