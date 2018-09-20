
**Kubernetes RABC Authorization**

Role-based access control (RBAC) is a method of regulating access to computer or network resources based on the roles of individual users within an enterprise.

RBAC uses the rbac.authorization.k8s.io API group to drive authorization decisions, allowing admins to dynamically configure policies through the Kubernetes API.

To enable RBAC, start the apiserver with `--autorization-mode=RABC`

To enable RBAC in an existing cluster we need to update `--authorization-mode` to RABC in `/etc/kubernetes/manifests/kube-apiserver.manifest`

In the RBAC API, a role contains rules that represent a set of permissions. Permissions are purely additive (there are no “deny” rules). A role can be defined within a namespace with a Role, or cluster-wide with a ClusterRole.

First A Kubernetes cluster with enough access to create namespaces and service accounts.

**Now if you want to configure namespace level access you need to follow below steps:**
* [Create service account](https://github.com/kushalkumar101/Kubernetes/wiki/Setup-RBAC-in-kubernetes-cluster#create-service-account)
* [Configure role with specific access](https://github.com/kushalkumar101/Kubernetes/wiki/Setup-RBAC-in-kubernetes-cluster#role-)
* [Bind role with service account](https://github.com/kushalkumar101/Kubernetes/wiki/Setup-RBAC-in-kubernetes-cluster#rolebinding-)
* [Create kubectl config file](https://github.com/kushalkumar101/Kubernetes/wiki/Setup-RBAC-in-kubernetes-cluster#update-kube-config-file)

**Else if you want to configure cluster level access, then need to configure listed things**
* [Create service account](https://github.com/kushalkumar101/Kubernetes/wiki/Setup-RBAC-in-kubernetes-cluster#create-service-account)
* [Configure cluster role ](https://github.com/kushalkumar101/Kubernetes/wiki/Setup-RBAC-in-kubernetes-cluster#clusterrole-)
* [Configure cluster role binding](https://github.com/kushalkumar101/Kubernetes/wiki/Setup-RBAC-in-kubernetes-cluster#clusterrolebinding-)
* [Create kubectl config file](https://github.com/kushalkumar101/Kubernetes/wiki/Setup-RBAC-in-kubernetes-cluster#update-kube-config-file)

# Create-Service-account

We’re going to create the user (service account), a role, and attach that role to that user.

```
apiVersion: v1
kind: ServiceAccount
metadata:
  name: <SERVICE_ACCOUNT_NAME>
  namespace: <NAMESPACE_NAME>
```

# Role:-

A Role can only be used to grant access to resources within a single namespace.
Role in the a namespace that can be used to grant read access to pods.

```
kind: Role
apiVersion: rbac.authorization.k8s.io/v1
metadata:
  namespace: <NAMESPACE_NAME>
  name: pod-reader
rules:
- apiGroups: [""]
  resources: ["pods"]
  verbs: ["get", "watch", "list"]
```

# RoleBinding:- 
A role binding grants the permissions defined in a role to a user or set of users. It holds a list of subjects (users, groups, or service accounts), and a reference to the role being granted. Permissions can be granted within a namespace with a RoleBinding, or cluster-wide with a ClusterRoleBinding.

A RoleBinding may reference a Role in the same namespace. The following RoleBinding grants the “pod-reader” role to the user within the namespace. This allows that user to read pods in the granted namespace.

roleRef is how you will actually create the binding. The kind will be either Role or ClusterRole, and the name will reference the name of the specific Role or ClusterRole you want. In the example below, this RoleBinding is using roleRef to bind the user to the Role created above named pod-reader

```
kind: RoleBinding
apiVersion: rbac.authorization.k8s.io/v1
metadata:
  name: read-pods
  namespace: <NAMESPACE_NAME>
subjects:
- kind: User
  name: <USER_NAME> # Name is case sensitive
  apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: Role
  name: pod-reader 
  apiGroup: rbac.authorization.k8s.io
```

# ClusterRole:- 
A ClusterRole can be used to grant the same permissions as a Role, but because they are cluster-scoped.
ClusterRole in the a cluster  that can be used to grant access to deployments in whole cluster and limit access to other resources.

```
apiVersion: rbac.authorization.k8s.io/v1beta1
kind: ClusterRole
metadata:
  name: deployments-clusterrole
rules:
  - apiGroups: ["extensions", "apps"]
    resources: ["deployments"]
    verbs: ["get" , "list"]
  - apiGroups: [""]
    resources: ["pods"]
    verbs: ["delete"]
```

# ClusterRoleBinding:-  
A ClusterRoleBinding may be used to grant permission at the cluster level and in all namespaces.
The following example allow get, list access on deployments in all namespaces and delete access on pods in all namespaces.

```
apiVersion: rbac.authorization.k8s.io/v1beta1
kind: ClusterRoleBinding
metadata:
  name: deployments-clusterrole-binding
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: deployments-clusterrole
subjects:
  - kind: ServiceAccount
    name: cluster-deployments
    namespace: <NAMESPACE_NAME>
```

# Update kube-config file

The first thing we need to do now is to get the name of the service account’s secret. Run the following command and copy the name of the secret.

`kubectl describe sa <SERVICE_ACCOUNT> -n <NAMESPACE_NAME>`

We now need to get the service account’s Token and the Certificate Authority. For this, we are going to read them using kubectl. Now, as Kubernetes secrets are base64 encoded, we’ll also need to decode them.
Here’s how you get the User Token:

`kubectl get secret <SERVICE_ACCOUNT_SECRETS> -n <NAMESPACE_NAME> -o "jsonpath={.data.token}" | base64 -d`

And here’s how you get the Certificate:

`kubectl get secret <SERVICE_ACCOUNT_SECRETS> -n <NAMESPACE_NAME> -o json`

We now have everything we need. The only thing remaining is creating the Kube config file, with the data we previously gathered:

```
apiVersion: v1
kindConfig
preferences: {}
clusters:
- cluster:
    certificate-authority-data: <PLACE_CERTIFICATE_HERE>
    server: https://<YOUR_KUBERNETES_API_ENDPOINT>
  name: <CLUSTER_IDENTITY>

# Define the user
users:
- name: <SERVICE_ACCOUNT_NAME>
  user:
    as-user-extra: {}
    token: <PLACE_USER_TOKEN_HERE>

# Define the context: linking a user to a cluster
contexts:
- context:
    cluster: <CLUSTER_IDENTITY>
    namespace: <NAMESPACE_NAME>
    user: <USER_NAME>
  name: <CONTEXT_NAME>

# Define current context
current-context: <CONTEXT_NAME>
```

