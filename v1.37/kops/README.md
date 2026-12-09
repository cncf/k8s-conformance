# kOps conformance

By following these steps you may reproduce the kOps Conformance e2e results on AWS.

Official documentation: https://kops.sigs.k8s.io/getting_started/aws/

## Requirements

- AWS CLI (https://aws.amazon.com/cli/), configured with credentials for an IAM user or role that has the `AdministratorAccess` managed policy attached.

### S3 buckets

kOps stores the cluster state in one S3 bucket and publishes the service account issuer discovery (OIDC) documents to a second one, which must be publicly readable. Bucket names are globally unique, so add your own prefix:

```shell
kops_state_bucket="<your-unique-prefix>-kops-conformance-state-store"
aws s3api create-bucket \
    --bucket ${kops_state_bucket} \
    --region us-east-1

kops_oidc_bucket="<your-unique-prefix>-kops-conformance-oidc-store"
aws s3api create-bucket \
    --bucket ${kops_oidc_bucket} \
    --region us-east-1 \
    --object-ownership BucketOwnerPreferred
aws s3api put-public-access-block \
    --bucket ${kops_oidc_bucket} \
    --public-access-block-configuration BlockPublicAcls=false,IgnorePublicAcls=false,BlockPublicPolicy=false,RestrictPublicBuckets=false
aws s3api put-bucket-acl \
    --bucket ${kops_oidc_bucket} \
    --acl public-read
```

### kOps and Sonobuoy

```shell
os="darwin"    # or "linux"
arch="arm64"   # or "amd64"

kops_version="v1.37.0"
curl -fsSLo ./kops "https://github.com/kubernetes/kops/releases/download/${kops_version}/kops-${os}-${arch}"
chmod +x ./kops

sonobuoy_version="0.57.5"
curl -fsSL "https://github.com/vmware-tanzu/sonobuoy/releases/download/v${sonobuoy_version}/sonobuoy_${sonobuoy_version}_${os}_${arch}.tar.gz" \
  | tar -xzf - sonobuoy
chmod +x ./sonobuoy
```

## Create the kOps cluster

```shell
export KOPS_CLUSTER_NAME=conformance.k8s.io
export KOPS_STATE_STORE=s3://${kops_state_bucket}

# Conformance tests require NodePort services to be reachable from the e2e
# test client, which kOps restricts by default. nodePortAccess opens them up.
./kops create cluster \
    --kubernetes-version v1.37.3 \
    --networking calico \
    --zones us-east-1a \
    --control-plane-size t3.large \
    --node-size t3.large \
    --node-count 4 \
    --discovery-store s3://${kops_oidc_bucket} \
    --set cluster.spec.nodePortAccess=0.0.0.0/0
./kops update cluster --yes --admin

# Wait for the instances to come up and bootstrap. This may take 5-10 minutes.
./kops validate cluster --wait 20m --count 3
```

## Run the conformance tests

A certified-conformance run executes all `[Conformance]` tests serially and takes 1.5-3 hours to complete:

```shell
./sonobuoy run --mode=certified-conformance --wait
results=$(./sonobuoy retrieve)
./sonobuoy results ${results}
mkdir ./results
tar xzf ${results} -C ./results

# The two files required for the CNCF submission:
cp ./results/plugins/e2e/results/global/e2e.log .
cp ./results/plugins/e2e/results/global/junit_01.xml .
```

## Cleanup

```shell
./sonobuoy delete --wait
./kops delete cluster --yes
aws s3 rb s3://${kops_state_bucket} --force
aws s3 rb s3://${kops_oidc_bucket} --force
rm -rf ./results ./sonobuoy* ./kops
```

## Notes

The submitted results were produced by the kOps CI conformance job ([e2e-kops-aws-conformance-1-37](https://prow.k8s.io/job-history/gs/kubernetes-ci-logs/logs/e2e-kops-aws-conformance-1-37)), which runs the same `[Conformance]` test suite through [kubetest2](https://github.com/kubernetes/kops/tree/master/tests/e2e) on an equivalent cluster configuration.
