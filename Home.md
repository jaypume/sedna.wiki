

```
apiVersion: sedna.io/v1alpha1
kind: Dataset
metadata:
  name: robot-delivery
spec:
  url: s3://robo-test/skill/31d073fc-8ea0-11ed-8ef4-0a53cc9c0d62/dataset/sedna_data/data.txt
  format: "txt"
  nodeName: 192.168.1.53
  credentialName: my
```

```
apiVersion: sedna.io/v1alpha1
kind: LifelongLearningJob
metadata:
  name: robot-delivery
spec:
  dataset:
    name: robot-delivery
    trainProb: 0.8
  trainSpec:
    template:
      spec:
        nodeName: node01
        dnsPolicy: ClusterFirstWithHostNet
        containers:
          - image: kubeedge/sedna-example-lifelong-learning-robo-rfnet:v0.x.x
            name: train-worker
            imagePullPolicy: IfNotPresent
#            command: ["bash"]
#            args: ["-c", "sleep 999999"]
            args: [ "train.py" ]
            env:
              - name: "train_ratio"
                value: "0.9"
            resources:
              limits:
                cpu: 4
                memory: 12Gi
              requests:
                cpu: 4
                memory: 12Gi
            volumeMounts:
              - mountPath: /dev/shm
                name: cache-volume
        volumes:
          - emptyDir:
              medium: Memory
              sizeLimit: 128Mi
            name: cache-volume
    trigger:
      checkPeriodSeconds: 30
      timer:
        start: 00:00
        end: 24:00
      condition:
        operator: ">"
        threshold: 100
        metric: num_of_samples
  evalSpec:
    template:
      spec:
        nodeName: node01
        dnsPolicy: ClusterFirstWithHostNet
        containers:
          - image: kubeedge/sedna-example-lifelong-learning-robo-rfnet:v0.x.x
            name: eval-worker
            imagePullPolicy: IfNotPresent
            args: ["evaluate.py"]
            env:
              - name: "operator"
                value: "<"
              - name: "model_threshold"  # Threshold for filtering deploy models
                value: "0"
            resources:
              limits:
                cpu: 4
                memory: 10Gi
              requests:
                cpu: 4
                memory: 10Gi
  deploySpec:
    template:
      spec:
        nodeName: node01
        dnsPolicy: ClusterFirstWithHostNet
        hostNetwork: true
        containers:
          - image: kubeedge/sedna-example-lifelong-learning-robo-rfnet:v0.x.x
            name: infer-worker
            imagePullPolicy: IfNotPresent
            args: ["predict.py"]
            env:
              - name: "test_data"
                value: "/home/data/test_data"
              - name: "unseen_save_url"
                value: "s3://robo-test/skill/31d073fc-8ea0-11ed-8ef4-0a53cc9c0d62/unseen_samples/"
              - name: "OOD_model"
                value: "s3://robo-test/skill/models/lr_model_no.model"
              - name: "OOD_thresh"
                value: "0.2"
              - name: "robo_skill"
                value: "curb_detection"
              - name: "ramp_detection"
                value: "s3://robo-test/skill/models/ramp_train1_200.pth"
              - name: "curb_detection"
                value: "s3://robo-test/skill/models/garden_epoch399.pth"
              - name: "stage"
                value: "inference"
              - name: "INFERENCE_RESULT_DIR"
                value: "/home/data/infer_results"
            volumeMounts:
              - name: inferdata
                mountPath: /home/data/infer_results
              - name: testdata
                mountPath: /home/data/test_data
            resources: # user defined resources
              limits:
                cpu: 6
                memory: 10Gi
              requests:
                cpu: 4
                memory: 10Gi
        volumes:   # user defined volumes
          - name: inferdata
            hostPath:
              path:  /data/infer_results
              type: DirectoryOrCreate
          - name: testdata
            hostPath:
              path:  /data/test_data
              type: DirectoryOrCreate

  credentialName: my
  outputDir: s3://robo-test/skill/31d073fc-8ea0-11ed-8ef4-0a53cc9c0d62/unseen_samples
```