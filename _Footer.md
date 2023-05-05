From b49fa7eba1fa4fec498fc263706eda612394481c Mon Sep 17 00:00:00 2001
From: p00390888 <pujie2@huawei.com>
Date: Fri, 5 May 2023 10:46:29 +0800
Subject: [PATCH] debug gm/lc

---
 Makefile                                      |   2 +-
 build/gm/Dockerfile                           |   4 +-
 build/lc/Dockerfile                           |   4 +-
 examples/build_image.sh                       |   5 +-
 ...earning-cityscapes-segmentation.Dockerfile |  38 +++++++
 .../lifelong_learning/atcii/yaml/atcii.yaml   |   8 +-
 .../lifelong_learning/atcii/yaml/dataset.yaml |   2 +-
 lib/sedna/backend/base.py                     |   5 +-
 lib/sedna/core/base.py                        |   1 +
 pkg/globalmanager/config/config.go            |   5 +-
 .../lifelonglearning/downstream.go            |   6 ++
 .../lifelonglearning/lifelonglearningjob.go   |  17 +--
 .../controllers/lifelonglearning/upstream.go  | 101 ++++++++++++++----
 pkg/globalmanager/runtime/types.go            |   7 +-
 .../lifelonglearning/lifelonglearningjob.go   |  23 +++-
 scripts/storage-initializer/build_image.sh    |   2 +-
 scripts/storage-initializer/download.py       |  11 +-
 17 files changed, 193 insertions(+), 48 deletions(-)
 create mode 100644 examples/lifelong-learning-cityscapes-segmentation.Dockerfile

diff --git a/Makefile b/Makefile
index 7a23168..03eac31 100644
--- a/Makefile
+++ b/Makefile
@@ -25,7 +25,7 @@ IMAGE_REPO ?= kubeedge
 PLATFORMS ?= linux/amd64,linux/arm64
 COMPONENTS ?= gm lc kb
 
-IMAGE_TAG ?= v0.3.0
+IMAGE_TAG ?= v0.x.x
 GO_LDFLAGS ?= ""
 
 # set allowDangerousTypes for allowing float
diff --git a/build/gm/Dockerfile b/build/gm/Dockerfile
index 3b31fda..d266e26 100644
--- a/build/gm/Dockerfile
+++ b/build/gm/Dockerfile
@@ -14,7 +14,7 @@
 
 # Add cross buildx improvement
 # _speed_buildx_for_go_
-FROM golang:1.16-alpine3.15 AS builder
+FROM golang:1.16-alpine3.13 AS builder
 LABEL stage=builder
 
 ARG GO_LDFLAGS
@@ -31,7 +31,7 @@ RUN make build WHAT=gm GO_LDFLAGS=$GO_LDFLAGS OUT_DIR=_output
 # ALT: just using go build
 # RUN CGO_ENABLED=0 go build -o _output/bin/sedna-gm -ldflags "$GO_LDFLAGS -w -s" cmd/sedna-gm/sedna-gm.go
 
-FROM alpine:3.11
+FROM golang:1.16-alpine3.13
 
 COPY --from=builder /code/_output/bin/sedna-gm /usr/local/bin/sedna-gm
 
diff --git a/build/lc/Dockerfile b/build/lc/Dockerfile
index 71b4f7a..c786d69 100644
--- a/build/lc/Dockerfile
+++ b/build/lc/Dockerfile
@@ -15,7 +15,7 @@
 # Add cross buildx improvement
 # LC has built sqlite3 which requires CGO with CGO_ENABLED=1
 # _speed_buildx_for_cgo_alpine_
-FROM golang:1.16-alpine3.15 AS builder
+FROM golang:1.16-alpine3.13 AS builder
 LABEL stage=builder
 
 ARG GO_LDFLAGS
@@ -30,7 +30,7 @@ COPY . .
 RUN make build WHAT=lc GO_LDFLAGS=$GO_LDFLAGS OUT_DIR=_output
 
 
-FROM alpine:3.11
+FROM golang:1.16-alpine3.13
 
 COPY --from=builder /code/_output/bin/sedna-lc /usr/local/bin/sedna-lc
 
diff --git a/examples/build_image.sh b/examples/build_image.sh
index a94ef0a..5810dac 100755
--- a/examples/build_image.sh
+++ b/examples/build_image.sh
@@ -57,7 +57,7 @@ fi
 
 cd "$(dirname "${BASH_SOURCE[0]}")"
 
-IMAGE_TAG=${IMAGE_TAG:-v0.5.0} 
+IMAGE_TAG=${IMAGE_TAG:-v0.x.x}
 EXAMPLE_REPO_PREFIX=${IMAGE_REPO}/sedna-example-
 
 dockerfiles_multiedgeinference=(
@@ -81,7 +81,8 @@ joint-inference-helmet-detection-little.Dockerfile
 )
 
 dockerfiles_lifelong_learning=(
-lifelong-learning-atcii-classifier.Dockerfile
+#lifelong-learning-atcii-classifier.Dockerfile
+lifelong-learning-cityscapes-segmentation.Dockerfile
 )
 
 dockerfiles_incremental_learning=(
diff --git a/examples/lifelong-learning-cityscapes-segmentation.Dockerfile b/examples/lifelong-learning-cityscapes-segmentation.Dockerfile
new file mode 100644
index 0000000..bc14285
--- /dev/null
+++ b/examples/lifelong-learning-cityscapes-segmentation.Dockerfile
@@ -0,0 +1,38 @@
+FROM pytorch/pytorch:1.5-cuda10.1-cudnn7-runtime
+
+RUN apt-get update
+RUN apt-get install libgl1-mesa-glx -y
+RUN apt-get install libglib2.0-dev -y
+
+COPY ./lib/requirements.txt /home
+COPY ./lib/requirements.dev.txt /home
+
+# install requirements of sedna lib
+RUN pip install -r /home/requirements.txt
+RUN pip install -r /home/requirements.dev.txt
+RUN pip install torchvision~=0.13.0
+RUN pip install Pillow
+RUN pip install tqdm
+RUN pip install protobuf~=3.20.1
+RUN pip install matplotlib
+RUN pip install python-multipart
+RUN pip install tensorboard
+RUN pip install watchdog
+RUN pip install imbalanced-learn
+
+RUN apt-get install wget -y
+RUN wget -P /root/.cache/torch/hub/checkpoints/ --no-check-certificate https://download.pytorch.org/models/resnet18-5c106cde.pth
+RUN wget -P /var/lib/sedna/kb/ --no-check-certificate https://kubeedge.obs.cn-north-1.myhuaweicloud.com/sedna-robo/models/index.pkl
+
+RUN apt-get update
+RUN apt-get install vim -y
+
+ENV PYTHONPATH "/home/lib"
+
+WORKDIR /home/work
+COPY ./lib /home/lib
+
+COPY ./examples/lifelong_learning/cityscapes  /home/work/
+WORKDIR /home/work/RFNet
+
+ENTRYPOINT ["python"]
\ No newline at end of file
diff --git a/examples/lifelong_learning/atcii/yaml/atcii.yaml b/examples/lifelong_learning/atcii/yaml/atcii.yaml
index c33fb6a..f65be36 100644
--- a/examples/lifelong_learning/atcii/yaml/atcii.yaml
+++ b/examples/lifelong_learning/atcii/yaml/atcii.yaml
@@ -9,7 +9,7 @@ spec:
   trainSpec:
     template:
       spec:
-        nodeName: 192.168.1.10
+        nodeName: 192.168.1.191
         containers:
           - image: kubeedge/sedna-example-lifelong-learning-atcii-classifier:v0.x.x
             name:  train-worker
@@ -21,7 +21,7 @@ spec:
               - name: "metric_name"
                 value: "mlogloss"
     trigger:
-      checkPeriodSeconds: 60
+      checkPeriodSeconds: 10
       timer:
         start: 02:00
         end: 24:00
@@ -32,7 +32,7 @@ spec:
   evalSpec:
     template:
       spec:
-        nodeName: 192.168.1.10
+        nodeName: 192.168.1.191
         containers:
           - image: kubeedge/sedna-example-lifelong-learning-atcii-classifier:v0.x.x
             name:  eval-worker
@@ -48,7 +48,7 @@ spec:
   deploySpec:
     template:
       spec:
-        nodeName: 192.168.1.10
+        nodeName: 192.168.1.191
         containers:
           - image: kubeedge/sedna-example-lifelong-learning-atcii-classifier:v0.x.x
             name:  infer-worker
diff --git a/examples/lifelong_learning/atcii/yaml/dataset.yaml b/examples/lifelong_learning/atcii/yaml/dataset.yaml
index cefac7b..5185c9b 100644
--- a/examples/lifelong_learning/atcii/yaml/dataset.yaml
+++ b/examples/lifelong_learning/atcii/yaml/dataset.yaml
@@ -5,4 +5,4 @@ metadata:
 spec:
   url: "/data/trainData.csv"
   format: "csv"
-  nodeName: 192.168.1.10
\ No newline at end of file
+  nodeName: edge1
\ No newline at end of file
diff --git a/lib/sedna/backend/base.py b/lib/sedna/backend/base.py
index 0e33924..08247b9 100644
--- a/lib/sedna/backend/base.py
+++ b/lib/sedna/backend/base.py
@@ -102,7 +102,10 @@ class BackendBase:
             "url": _url,
             "metrics": result,
             "current_metric": metric_value,
-            "classes": "road, fence"
+            "classes": [
+                "road",
+                "fence"
+            ]
         }]
         return results
 
diff --git a/lib/sedna/core/base.py b/lib/sedna/core/base.py
index 1a655ff..637eefc 100644
--- a/lib/sedna/core/base.py
+++ b/lib/sedna/core/base.py
@@ -176,6 +176,7 @@ class JobBase:
         if task_info:
             message["ownerInfo"] = task_info
         try:
+            self.log.info(f"========= message is {message}")
             LCClient.send(self.lc_server, self.worker_name, message)
         except Exception as err:
             self.log.error(err)
diff --git a/pkg/globalmanager/config/config.go b/pkg/globalmanager/config/config.go
index c558f75..6d76523 100644
--- a/pkg/globalmanager/config/config.go
+++ b/pkg/globalmanager/config/config.go
@@ -17,8 +17,8 @@ limitations under the License.
 package config
 
 import (
+	"encoding/json"
 	"io/ioutil"
-
 	v1 "k8s.io/api/core/v1"
 	"k8s.io/apimachinery/pkg/util/validation/field"
 	"k8s.io/klog/v2"
@@ -135,4 +135,7 @@ var Config ControllerConfig
 // InitConfigure inits config
 func InitConfigure(cc *ControllerConfig) {
 	Config = *cc
+
+	tmpStr, _ := json.Marshal(Config)
+	klog.Infof("==== config is %s", tmpStr)
 }
diff --git a/pkg/globalmanager/controllers/lifelonglearning/downstream.go b/pkg/globalmanager/controllers/lifelonglearning/downstream.go
index 4e47e64..62abcb4 100644
--- a/pkg/globalmanager/controllers/lifelonglearning/downstream.go
+++ b/pkg/globalmanager/controllers/lifelonglearning/downstream.go
@@ -31,6 +31,7 @@ import (
 func (c *Controller) syncToEdge(eventType watch.EventType, obj interface{}) error {
 	job, ok := obj.(*sednav1.LifelongLearningJob)
 	if !ok {
+		klog.Infof("get job %s failed, stop to sync to edge", job.Name)
 		return nil
 	}
 
@@ -54,6 +55,7 @@ func (c *Controller) syncToEdge(eventType watch.EventType, obj interface{}) erro
 	var deployNodeName string
 
 	getAnnotationsNodeName := func(nodeName sednav1.LLJobStage) string {
+		klog.V(4).Infof("==== getAnnotationsNodeName return %s", job.Name)
 		return runtime.AnnotationsKeyPrefix + string(nodeName)
 	}
 	ann := job.GetAnnotations()
@@ -88,6 +90,7 @@ func (c *Controller) syncToEdge(eventType watch.EventType, obj interface{}) erro
 	jobStage := latestCondition.Stage
 
 	syncJobWithNodeName := func(nodeName string) {
+		//klog.Infof("==== syncJobWithNodeName nodeName is %s, job name is %s ", nodeName, job.Name)
 		if err := c.sendToEdgeFunc(nodeName, eventType, job); err != nil {
 			klog.Warningf("Error to sync lifelong learning job %s to node %s in stage %s: %v",
 				job.Name, nodeName, jobStage, err)
@@ -108,10 +111,13 @@ func (c *Controller) syncToEdge(eventType watch.EventType, obj interface{}) erro
 	doJobStageEvent := func(nodeName string) {
 		switch currentType {
 		case sednav1.LLJobStageCondWaiting:
+			klog.Infof("==== LLJobStageCondWaiting, dataset nodeName is %s", nodeName)
 			syncJobWithNodeName(dsNodeName)
 		case sednav1.LLJobStageCondRunning:
+			klog.Infof("==== LLJobStageCondRunning, nodeName is %s", nodeName)
 			syncJobWithNodeName(nodeName)
 		case sednav1.LLJobStageCondCompleted, sednav1.LLJobStageCondFailed:
+			klog.Infof("==== LLJobStageCondCompleted, nodeName is %s", nodeName)
 			if !isJobResidentNode(nodeName) {
 				// delete LC's job from nodeName that's different from dataset node when worker's status
 				// is completed or failed.
diff --git a/pkg/globalmanager/controllers/lifelonglearning/lifelonglearningjob.go b/pkg/globalmanager/controllers/lifelonglearning/lifelonglearningjob.go
index f17b1a0..ee14bde 100644
--- a/pkg/globalmanager/controllers/lifelonglearning/lifelonglearningjob.go
+++ b/pkg/globalmanager/controllers/lifelonglearning/lifelonglearningjob.go
@@ -135,6 +135,7 @@ func (c *Controller) enqueueByPod(pod *v1.Pod, immediate bool) {
 // When a pod is created, enqueue the controller that manages it and update it's expectations.
 func (c *Controller) addPod(obj interface{}) {
 	pod := obj.(*v1.Pod)
+	klog.Infof("==== start to Add pod, pod name is %s", pod.Name)
 	if pod.DeletionTimestamp != nil {
 		// on a restart of the controller, it's possible a new pod shows up in a state that
 		// is already pending deletion. Prevent the pod from being a creation observation.
@@ -283,23 +284,25 @@ func (c *Controller) sync(key string) (bool, error) {
 
 	if needUpdated {
 		if err := c.updateJobStatus(&job); err != nil {
+			klog.Infof("==== needUpdated, err is %s", err)
 			return forget, err
 		}
 
 		if jobFailed && !IsJobFinished(&job) {
+			klog.Infof("==== err is %s", err)
 			// returning an error will re-enqueue LifelongLearningJob after the backoff period
 			return forget, fmt.Errorf("failed pod(s) detected for lifelonglearningjob key %q", key)
 		}
 
 		forget = true
 	}
-
 	return forget, err
 }
 
 // setWorkerNodeNameOfJob sets the worker nodeName of the specified job
 // which is used for downstream to sync job info to the specified LC located in nodeName.
 func (c *Controller) setWorkerNodeNameOfJob(job *sednav1.LifelongLearningJob, jobStage string, nodeName string) error {
+	//klog.Infof("==== setWorkerNodeNameOfJob job name is %s, job Stage is %s, nodeName is %s", job.Name, jobStage, nodeName)
 	key := runtime.AnnotationsKeyPrefix + jobStage
 
 	return c.addJobAnnotations(job, key, nodeName)
@@ -356,8 +359,8 @@ func (c *Controller) transitJobState(job *sednav1.LifelongLearningJob) (bool, er
 	if len(jobConditions) > 0 {
 		// get latest pod and pod status
 		latestCondition = (jobConditions)[len(jobConditions)-1]
-		klog.V(2).Infof("lifelonglearning job %v/%v latest stage %v:", job.Namespace, job.Name,
-			latestCondition.Stage)
+		//klog.V(2).Infof("lifelonglearning job %v/%v latest stage %v:", job.Namespace, job.Name,
+		//	latestCondition.Stage)
 		pod = c.getSpecifiedPods(job, string(latestCondition.Stage))
 
 		if pod != nil {
@@ -368,6 +371,8 @@ func (c *Controller) transitJobState(job *sednav1.LifelongLearningJob) (bool, er
 	currentType := latestCondition.Type
 	newConditionType = currentType
 
+	//klog.Infof("==== stage is %s, type is %s, name is %s", jobStage, currentType, job.Name)
+
 	switch currentType {
 	case initialType:
 		newConditionType = sednav1.LLJobStageCondWaiting
@@ -427,7 +432,7 @@ func (c *Controller) transitJobState(job *sednav1.LifelongLearningJob) (bool, er
 		// do nothing when given other type out of cases
 	}
 
-	klog.V(2).Infof("lifelonglearning job %v/%v, conditions: %v", job.Namespace, job.Name, jobConditions)
+	//klog.V(2).Infof("lifelonglearning job %v/%v, conditions: %v", job.Namespace, job.Name, jobConditions)
 	if latestCondition.Type != newConditionType {
 		job.Status.Conditions = append(job.Status.Conditions, NewJobCondition(newConditionType, jobStage))
 		needUpdated = true
@@ -780,8 +785,8 @@ func (c *Controller) createInferPod(job *sednav1.LifelongLearningJob) error {
 		"NAMESPACE":   job.Namespace,
 		"JOB_NAME":    job.Name,
 		"WORKER_NAME": "inferworker-" + utilrand.String(5),
-
-		"LC_SERVER": c.cfg.LC.Server,
+		"LC_SERVER":   c.cfg.LC.Server,
+		"OUTPUT_URL":  job.Spec.OutputDir,
 	}
 
 	workerParam.WorkerType = runtime.InferencePodType
diff --git a/pkg/globalmanager/controllers/lifelonglearning/upstream.go b/pkg/globalmanager/controllers/lifelonglearning/upstream.go
index 4d2bf5d..4e80b31 100644
--- a/pkg/globalmanager/controllers/lifelonglearning/upstream.go
+++ b/pkg/globalmanager/controllers/lifelonglearning/upstream.go
@@ -95,6 +95,22 @@ func (c *Controller) appendStatusCondition(name, namespace string, cond sednav1.
 		}
 		job.Status.Conditions = append(job.Status.Conditions, cond)
 		_, err = client.UpdateStatus(context.TODO(), job, metav1.UpdateOptions{})
+
+		//patchData := map[string]interface{}{
+		//	"status": map[string]interface{}{
+		//		"conditions": job.Status.Conditions,
+		//	},
+		//}
+		//patchByte, _ := json.Marshal(patchData)
+		//result, err := client.Patch(context.TODO(), name, types.MergePatchType, patchByte, metav1.PatchOptions{})
+		//if err != nil {
+		//	klog.Infof("job [%s] conditions update fails", job.Name)
+		//	return err
+		//}
+		//
+		//tmpStr, _ := json.Marshal(result)
+		//klog.Infof("==== patch result is %s", tmpStr)
+
 		return err
 	})
 }
@@ -102,16 +118,12 @@ func (c *Controller) appendStatusCondition(name, namespace string, cond sednav1.
 func (c *Controller) updateStatusKnowledgeBase(name, namespace string, cd ConditionData) error {
 	client := c.client.LifelongLearningJobs(namespace)
 	return runtime.RetryUpdateStatus(name, namespace, func() error {
-		job, err := client.Get(context.TODO(), name, metav1.GetOptions{})
-		if err != nil {
-			return err
-		}
 
 		// check if models field exits
-		if cd.Output == nil || cd.Output.Models == nil {
+		if cd.Output == nil || cd.Output.Models == nil || len(cd.Output.Models) == 0 {
+			klog.Infof("==== output models is nil, name is %s", name)
 			return nil
 		}
-		klog.Infof("==== models is %+v", cd.Output.Models)
 
 		numberOfSamples := 0
 		aiModels := sednav1.AIModels{}
@@ -120,12 +132,22 @@ func (c *Controller) updateStatusKnowledgeBase(name, namespace string, cd Condit
 		aiclasses.NumberOfAIClasses = len(aiclasses.ListOfAIClasses)
 
 		for _, m := range cd.Output.Models {
-			am := sednav1.AIModel{}
-			am.ModelID = m.URL
-			am.NumberOfTrainSamples = m.NumberOfLabeledUnseenSample
-			am.AveragePrecision = m.CurrentMetric
+			tmpStr, _ := json.Marshal(m)
+			klog.Infof("==== CurrentMetric is %s", tmpStr)
+			for modelName, metrics := range m.CurrentMetric {
+				am := sednav1.AIModel{}
+				am.ModelID = modelName
+				// TODO: 当前只有单个任务整体的样本数量，没有区分单个模型的样本量，所以只能读取整体的
+				am.NumberOfTrainSamples = m.NumberOfLabeledUnseenSample
+
+				for _, v := range metrics {
+					am.AveragePrecision = v
+					// TODO: 当前不支持展示多个指标，只有单个指标，所以这里只读取一次。
+					break
+				}
+				aiModels.ListOfAIModels = append(aiModels.ListOfAIModels, am)
+			}
 			numberOfSamples += m.NumberOfLabeledUnseenSample
-			aiModels.ListOfAIModels = append(aiModels.ListOfAIModels, am)
 		}
 		aiModels.NumberOfAIModels = len(aiModels.ListOfAIModels)
 
@@ -140,11 +162,38 @@ func (c *Controller) updateStatusKnowledgeBase(name, namespace string, cd Condit
 			Samples:   samples,
 		}
 
+		job, err := client.Get(context.TODO(), name, metav1.GetOptions{})
+		if err != nil {
+			klog.Infof("client get name error, name is %s, error is %s", name, err)
+			return err
+		}
+
 		job.Status.KnowledgeBase = kb
 		_, err = client.UpdateStatus(context.TODO(), job, metav1.UpdateOptions{})
-		//client.Patch(context.TODO(), name, types.MergePatchType)
-		klog.Infof("job [%s] knowledge base is %+v", job.Name, job.Status.KnowledgeBase)
-		return err
+
+		if err != nil {
+			klog.Infof("======== update status error, err msg is %v", err)
+			return err
+		}
+
+		//patchData := map[string]interface{}{
+		//	"Status": map[string]interface{}{
+		//		"KnowledgeBase": kb,
+		//	},
+		//}
+		//
+		//patchByte, _ := json.Marshal(patchData)
+		//result, err := client.Patch(context.TODO(), name, types.MergePatchType, patchByte, metav1.PatchOptions{})
+		//
+		//tmpStr, _ := json.Marshal(result)
+		//klog.Infof("==== patch result is %s", tmpStr)
+		//
+		//if err != nil {
+		//	klog.Infof("job [%s] knowledge base is %+v", job.Name, kb)
+		//	return err
+		//}
+
+		return nil
 	})
 }
 
@@ -157,19 +206,22 @@ func (c *Controller) updateFromEdge(name, namespace, operation string, content [
 
 	err := json.Unmarshal(content, &jobStatus)
 	if err != nil {
+		klog.Errorf("json unmarshal error, content is %s, err is %v", content, err)
 		return err
 	}
 
+	klog.Infof("==== [%s], content is %s", jobStatus.Status, content)
+
 	// Get the condition data.
 	// Here unmarshal and marshal immediately to skip the unnecessary fields
 	var condData ConditionData
 	err = json.Unmarshal(content, &condData)
 	if err != nil {
+		klog.Errorf("json unmarshal error, content is %s, err is %v", content, err)
 		return err
 	}
 
 	condDataBytes, _ := json.Marshal(&condData)
-	klog.Infof("================ condDataBytes is %s", condDataBytes)
 
 	cond := sednav1.LLJobCondition{
 		Status:             v1.ConditionTrue,
@@ -187,7 +239,9 @@ func (c *Controller) updateFromEdge(name, namespace, operation string, content [
 	case "deploy":
 		cond.Stage = sednav1.LLJobDeploy
 	default:
-		return fmt.Errorf("invalid condition stage: %v", jobStatus.Phase)
+		errStr := fmt.Errorf("invalid condition stage: %v", jobStatus.Phase)
+		klog.Info(errStr)
+		return errStr
 	}
 
 	switch strings.ToLower(jobStatus.Status) {
@@ -200,18 +254,23 @@ func (c *Controller) updateFromEdge(name, namespace, operation string, content [
 	case "waiting":
 		cond.Type = sednav1.LLJobStageCondWaiting
 	default:
-		return fmt.Errorf("invalid condition type: %v", jobStatus.Status)
+		errStr := fmt.Errorf("invalid condition type: %v", jobStatus.Status)
+		klog.Info(errStr)
+		return errStr
 	}
 
-	err = c.appendStatusCondition(name, namespace, cond)
+	err = c.updateStatusKnowledgeBase(name, namespace, condData)
 	if err != nil {
-		return fmt.Errorf("failed to append condition, err:%w", err)
+		klog.Infof("failed to update KnowledgeBase, err:%w", err)
+		return err
 	}
 
-	err = c.updateStatusKnowledgeBase(name, namespace, condData)
+	err = c.appendStatusCondition(name, namespace, cond)
 	if err != nil {
-		return fmt.Errorf("failed to update KnowledgeBase, err:%w", err)
+		klog.Infof("failed to append condition, err:%w", err)
+		return err
 	}
+
 	return nil
 }
 
diff --git a/pkg/globalmanager/runtime/types.go b/pkg/globalmanager/runtime/types.go
index 9dfbff1..5975ce1 100644
--- a/pkg/globalmanager/runtime/types.go
+++ b/pkg/globalmanager/runtime/types.go
@@ -60,7 +60,7 @@ type Model struct {
 	Devices       []string               `json:"device_soc_versions,omitempty"`
 	Metrics       map[string]interface{} `json:"metrics,omitempty"`
 	HistoryMetric float32                `json:"history_metric,omitempty"`
-	CurrentMetric float32                `json:"current_metric,omitempty"`
+	CurrentMetric map[string]ModelMetric `json:"current_metric,omitempty"`
 	Classes       []string               `json:"classes"`
 
 	//TODO:这些应该被挪到Model对象外面。
@@ -69,6 +69,11 @@ type Model struct {
 	NumberOfUnseenSample        int `json:"number_of_unseen_sample,omitempty"`
 }
 
+// ModelMetric map of "metric_name": "metric_value"
+// example:
+// {"mIoU": 0.2222, "acc", 0.1111}
+type ModelMetric map[string]float32
+
 func (m *Model) GetURL() string {
 	return m.URL
 }
diff --git a/pkg/localcontroller/managers/lifelonglearning/lifelonglearningjob.go b/pkg/localcontroller/managers/lifelonglearning/lifelonglearningjob.go
index 3c62bae..1213f00 100644
--- a/pkg/localcontroller/managers/lifelonglearning/lifelonglearningjob.go
+++ b/pkg/localcontroller/managers/lifelonglearning/lifelonglearningjob.go
@@ -168,7 +168,7 @@ func (lm *Manager) startJob(name string) {
 	}
 
 	if err = lm.initJob(job, name); err != nil {
-		klog.Errorf("failed to init job(%s): %+v", name)
+		klog.Errorf("failed to init job(%s): %+v", name, err)
 		return
 	}
 
@@ -281,6 +281,10 @@ func (lm *Manager) evalTask(job *Job) error {
 				jobConfig.UniqueIdentifier, err)
 		}
 
+		// 这个触发器是指，LC已经告诉GM可以触发Eval worker了，
+		// 边侧在重启之后会ready，后续将会变成completed
+		// 这里的ready和completed状态不要和整体状态变迁图中的状态弄混淆。
+		// https://github.com/kubeedge/sedna/blob/main/docs/proposals/images/incremental-learning-state-machine.png
 		if jobConfig.EvalTriggerStatus == TriggerReadyStatus {
 			payload, err := lm.triggerEvalTask(job)
 			if err != nil {
@@ -289,6 +293,9 @@ func (lm *Manager) evalTask(job *Job) error {
 				return err
 			}
 
+			tmpStr, _ := json.Marshal(payload)
+			klog.Infof("====  payload is %s", tmpStr)
+
 			err = lm.Client.WriteMessage(payload, job.getHeader())
 			if err != nil {
 				klog.Errorf("job(%s) failed to write message: %v", jobConfig.UniqueIdentifier, err)
@@ -352,6 +359,7 @@ func (lm *Manager) triggerTrainTask(job *Job) (interface{}, bool, error) {
 		numOfSamples: len(jobConfig.DataSamples.TrainSamples),
 	}
 
+	// 触发的训练条件判断
 	isTrigger := jobConfig.TrainTrigger.Trigger(samples)
 
 	if !isTrigger {
@@ -384,6 +392,7 @@ func (lm *Manager) triggerTrainTask(job *Job) (interface{}, bool, error) {
 		DataIndexURL: dataIndexURL,
 		OutputDir:    outputDir,
 	}
+	//发送到GM，然后创建训练worker容器
 	msg := clienttypes.UpstreamMessage{
 		Phase:  string(sednav1.LLJobTrain),
 		Status: string(sednav1.LLJobStageCondReady),
@@ -403,6 +412,7 @@ func (lm *Manager) triggerEvalTask(job *Job) (*clienttypes.UpstreamMessage, erro
 
 	ms := lm.getJobStageModel(job, latestCondition.Stage)
 	if ms == nil {
+		klog.Errorf("job %s stage %s model is nil", job.Name, latestCondition)
 		return nil, err
 	}
 
@@ -435,6 +445,9 @@ func (lm *Manager) triggerEvalTask(job *Job) (*clienttypes.UpstreamMessage, erro
 		Input:  &input,
 	}
 
+	tmpStr, _ := json.Marshal(msg)
+	klog.Infof("==== msg is %s", tmpStr)
+
 	return msg, nil
 }
 
@@ -943,6 +956,10 @@ func (lm *Manager) monitorWorker() {
 	for {
 		workerMessageChannel := lm.WorkerMessageChannel
 		workerMessage, ok := <-workerMessageChannel
+
+		tmpStr, _ := json.Marshal(workerMessage)
+		klog.Infof("====  From Worker: %s", tmpStr)
+
 		if !ok {
 			break
 		}
@@ -965,6 +982,10 @@ func (lm *Manager) monitorWorker() {
 			Status: workerMessage.Status,
 			Output: &wo,
 		}
+
+		tmpStr, _ = json.Marshal(msg)
+		klog.Infof("==== To GM: %s", tmpStr)
+
 		if err := lm.Client.WriteMessage(msg, job.getHeader()); err != nil {
 			klog.Errorf("job(%s) failed to write message: %v", name, err)
 			continue
diff --git a/scripts/storage-initializer/build_image.sh b/scripts/storage-initializer/build_image.sh
index 21feb1d..b868597 100755
--- a/scripts/storage-initializer/build_image.sh
+++ b/scripts/storage-initializer/build_image.sh
@@ -17,7 +17,7 @@
 cd "$(dirname "${BASH_SOURCE[0]}")"
 
 IMAGE_REPO=${IMAGE_REPO:-kubeedge}
-IMAGE_TAG=${IMAGE_TAG:-v0.2.0}
+IMAGE_TAG=${IMAGE_TAG:-v0.3.0}
 
 REPO_PREFIX=${IMAGE_REPO}/sedna-storage-initializer
 IMAGE=${REPO_PREFIX}:${IMAGE_TAG}
diff --git a/scripts/storage-initializer/download.py b/scripts/storage-initializer/download.py
index 65a2d34..9d178a9 100644
--- a/scripts/storage-initializer/download.py
+++ b/scripts/storage-initializer/download.py
@@ -25,15 +25,15 @@ import logging
 import mimetypes
 import os
 import re
-import sys
 import shutil
-import tempfile
 import tarfile
+import tempfile
 import zipfile
+from urllib.parse import urlparse
 
 import minio
 import requests
-from urllib.parse import urlparse
+import sys
 
 _S3_PREFIX = "s3://"
 _OBS_PREFIX = "obs://"
@@ -49,7 +49,10 @@ LOG = logging.getLogger(__name__)
 
 def setup_logger():
     format = '%(asctime)s %(levelname)s %(funcName)s:%(lineno)s] %(message)s'
-    logging.basicConfig(format=format)
+    logging.basicConfig(
+        format=format,
+        filename='/downloads/storage-initializer.log'
+    )
     LOG.setLevel(os.getenv('LOG_LEVEL', 'INFO'))
 
 
-- 
2.37.3.windows.1

