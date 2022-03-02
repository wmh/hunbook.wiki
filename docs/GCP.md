
#

* [Authenticating as a service account](https://cloud.google.com/docs/authentication/production#auth-cloud-implicit-nodejs)
  * NodeJS 版本不用指定 project-id

# on-premises

```sh
sudo sysctl -w net.netfilter.nf_conntrack_max=131072
```

## anthos clusters on bare metal

* `anthos` - https://cloud.google.com/anthos
  * https://cloud.google.com/anthos/clusters/docs/bare-metal/latest/quickstart (這比下面那個簡單多了！)
    * 有影片介紹
  * 本地機器硬體要求：
    * https://cloud.google.com/anthos/clusters/docs/bare-metal/latest/installing/install-prereq
    * https://cloud.google.com/anthos/clusters/docs/bare-metal/latest/installing/hardware
  * 有些問題可能要先手動處理
    * https://cloud.google.com/anthos/clusters/docs/bare-metal/latest/troubleshooting/known-issues
  * Anthos UI 權限
    * https://cloud.google.com/anthos/multicluster-management/gateway/setup

### hybird test again

```sh
export GOOGLE_APPLICATION_CREDENTIALS=/home/wmh/.config/gcloud/application_default_credentials.json
export CLOUD_PROJECT_ID=test-anthos-99
./bmctl create config -c hybrid1 --enable-apis --create-service-accounts --project-id=test-anthos-99
./bmctl create cluster -c hybrid1
```



### admin - failed

```sh
./bmctl create config -c cluster1 \
  --enable-apis --create-service-accounts --project-id=test-anthos-99
```

```sh
./bmctl check config --cluster cluster1
./bmctl check preflight --cluster cluster1
./bmctl create cluster -c cluster1
./bmctl reset --cluster cluster1
```

```sh
kubectl --kubeconfig bmctl-workspace/cluster1/cluster1-kubeconfig get nodes
```

```sh
./bmctl update credentials -c cluster1 --gcr-key-path=gotrace-dev.key --kubeconfig=bmctl-workspace/cluster1/cluster1-kubeconfig
```

## gcloud use service account

```sh
gcloud auth activate-service-account [ACCOUNT] --key-file=KEY_FILE
```

## OLD - DEPRECATED!!

* (OLD) https://cloud.google.com/anthos/clusters/docs/bare-metal/how-to/quickstart

```sh
gcloud iam service-accounts create baremetal-gcr

gcloud iam service-accounts keys create gcr.json \
  --iam-account=baremetal-gcr@test-anthos-99.iam.gserviceaccount.com \
  --project=test-anthos-99

gcloud auth activate-service-account --key-file=gcr.json

gsutil cp gs://anthos-baremetal-release/bmctl/1.10.0/linux-amd64/bmctl ./
chmod a+x bmctl

gcloud services enable --project=test-anthos-99 \
  container.googleapis.com \
  gkeconnect.googleapis.com \
  gkehub.googleapis.com \
  cloudresourcemanager.googleapis.com \
  anthos.googleapis.com

gcloud iam service-accounts create connect-agent-svc-account \
  --project=test-anthos-99

gcloud projects add-iam-policy-binding test-anthos-99 \
  --member="serviceAccount:connect-agent-svc-account@test-anthos-99.iam.gserviceaccount.com" \
  --role="roles/gkehub.connect"

gcloud iam service-accounts keys create connect-agent.json \
  --iam-account=connect-agent-svc-account@test-anthos-99.iam.gserviceaccount.com \
  --project=test-anthos-99

gcloud iam service-accounts create connect-register-svc-account \
  --project=test-anthos-99

gcloud projects add-iam-policy-binding test-anthos-99 \
  --member="serviceAccount:connect-register-svc-account@test-anthos-99.iam.gserviceaccount.com" \
  --role=roles/gkehub.admin

gcloud iam service-accounts keys create connect-register.json \
  --iam-account=connect-register-svc-account@test-anthos-99.iam.gserviceaccount.com \
  --project=test-anthos-99

gcloud services enable --project test-anthos-99 \
  anthos.googleapis.com \
  anthosgke.googleapis.com \
  cloudresourcemanager.googleapis.com \
  container.googleapis.com \
  gkeconnect.googleapis.com \
  gkehub.googleapis.com \
  serviceusage.googleapis.com \
  stackdriver.googleapis.com \
  monitoring.googleapis.com \
  logging.googleapis.com \

# 文件遺漏
gcloud services enable --project test-anthos-99 opsconfigmonitoring.googleapis.com
gcloud services enable --project test-anthos-99 anthosaudit.googleapis.com

gcloud iam service-accounts create logging-monitoring-svc-account \
  --project=test-anthos-99

gcloud projects add-iam-policy-binding test-anthos-99 \
  --member="serviceAccount:logging-monitoring-svc-account@test-anthos-99.iam.gserviceaccount.com" \
  --role="roles/logging.logWriter"

gcloud projects add-iam-policy-binding test-anthos-99 \
  --member="serviceAccount:logging-monitoring-svc-account@test-anthos-99.iam.gserviceaccount.com" \
  --role="roles/monitoring.metricWriter"

## 文件遺漏 (monitoring.dashboards.create)
gcloud projects add-iam-policy-binding test-anthos-99 \
  --member="serviceAccount:logging-monitoring-svc-account@test-anthos-99.iam.gserviceaccount.com" \
  --role="roles/monitoring.editor"

gcloud iam service-accounts keys create cloud-ops.json \
  --iam-account=logging-monitoring-svc-account@test-anthos-99.iam.gserviceaccount.com \
  --project=test-anthos-99

apt install openssh-server
```
