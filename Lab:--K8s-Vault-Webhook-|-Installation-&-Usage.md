# K8s-Vault-Webhook | Installation & Usage

In this lab we will be looking into the installation part of the K8s-Vault-Webhook and also looking into how this works and fetches the values stored in Environments without printing them inside logs.

- Setup k8s-vault-webhook in your own Kubernetes cluster, if you are using cluster shared by us then please skip this step.
- There is an already credential created in AWS Secret Manager with your <team-name> and it has a key called- “MYSQL_ROOT_PASSWORD”.
- Prepare a Kubernetes manifests to deploy MySQL and provide the secret details inside the annotations and make sure to use IAM role in the annotations which is provided to you.
- Deploy the manifest, the get inside the pod and try to see if you are able to see MYSQL_ROOT_PASSWORD in the environment variables. Also, try to access the MYSQL with the password called <team-name>awssecretmanager.


### Let's Start Now

#### Setup `k8s-vault-webhook` in your own Kubernetes cluster, if you are using cluster shared by us then please skip this step.

First create the namespace with your name or your team name.

```bash
kubectl create namespace <YOUR-NAME>
```

For Installation of `k8s-vault-webhook` on your NS, you can follow the mentioned documentation link. 

* [k8s-vault-webhook-installation](https://ot-container-kit.github.io/k8s-vault-webhook/guide/installation.html)

**NOTE: Make sure you are updating the namespace name from `vault` to `YOUR-NAMESPACE-NAME`.**

#### There is an already credential created in AWS Secret Manager with your <team-name> and it has a key called- “MYSQL_ROOT_PASSWORD”.

As there is already credentials has been created but still if you want to look that How it is happening then you can checkout below link.

* [AWS Secret Manager Secret Creation](https://ot-container-kit.github.io/k8s-vault-webhook/guide/aws-secret-manager.html#secret-manager-setup)

#### Prepare a Kubernetes manifests to deploy MySQL and provide the secret details inside the annotations and make sure to use IAM role in the annotations which is provided to you.

Now, Let's prepare the manifest where we will be using `IAM ROLE ARN` to fetch our CREDS those we stored in `AWS Secret Manager`.

```bash
$ cat << EOF > ./aws-mysql.yaml
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: k8s-aws-mysql
  labels:
    app: k8s-aws-mysql
spec:
  selector:
    matchLabels:
      app: k8s-aws-mysql
      tier: mysql
  strategy:
    type: Recreate
  template:
    metadata:
      labels:
        app: k8s-aws-mysql
        tier: mysql
      annotations:
        aws.opstree.secret.manager/enabled: "true"
        aws.opstree.secret.manager/region: "us-west-2"
        # Use this role-arn if cluster is configured in AWS
        aws.opstree.secret.manager/role-arn: "arn:aws:iam::702037529261:role/secret-manager-role"
        aws.opstree.secret.manager/secret-name: "test-secret"
    spec:
      containers:
      - image: opstree/mysql:latest
        name: mysql
        ports:
        - containerPort: 3306
          name: mysql
EOF
```

If you will read the YAML file then you will see that we have added `ROLE-ARN` so that it can fetch the secret from `AWS Secret Manager`.

#### Deploy the manifest, the get inside the pod and try to see if you are able to see MYSQL_ROOT_PASSWORD in the environment variables. Also, try to access the MYSQL with the password called <team-name>awssecretmanager.

Now deplot the manifest and you will see that POD has been started successfully.

```bash
kubectl get pods -n <YOUR-NAMESPACE-NAME>
```

![](https://github.com/OT-TRAINING/k8s-vault-webhook/blob/main/1.png)

Now let's try to get inside the mysql pod and see if the AWS Secret Manager's password is working fine or not.

```bash
kubectl -n vault exec -it k8s-aws-mysql-5d7c444b48-jclf4 \
    -- mysql -u root -pawspassword -e "show databases;"
```

![](https://github.com/OT-TRAINING/k8s-vault-webhook/blob/main/2.png)

Also, try to check the value in environment variable of MySQL pod.

```bash
kubectl -n vault exec -it k8s-aws-mysql-5d7c444b48-jclf4 \
    -- env | grep ROOT
```

![](https://github.com/OT-TRAINING/k8s-vault-webhook/blob/main/3.png)

**THANK YOU**

