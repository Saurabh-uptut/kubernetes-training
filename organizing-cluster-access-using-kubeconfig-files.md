# Organizing Cluster Access Using kubeconfig Files

Use `kubeconfig` files to organize information about clusters, users, namespaces, and authentication mechanisms. The `kubectl` command-line tool uses kubeconfig files to find the information it needs to choose a cluster and communicate with the API server of a cluster.

### Supporting multiple clusters, users, and authentication mechanisms <a href="#supporting-multiple-clusters-users-and-authentication-mechanisms" id="supporting-multiple-clusters-users-and-authentication-mechanisms"></a>

Suppose you have several clusters, and your users and components authenticate in various ways. For example:

* A running `kubelet` might authenticate using certificates.
* A user might authenticate using tokens.
* Administrators might have sets of certificates that they provide to individual users.

With `kubeconfig` files, you can organize your clusters, users, and namespaces. You can also define contexts to quickly and easily switch between clusters and namespaces.

### Context<br>

A _context_ element in a kubeconfig file is used to group access parameters under a convenient name. Each context has three parameters: cluster, namespace, and user. By default, the `kubectl` command-line tool uses parameters from the _current context_ to communicate with the cluster.

To choose the current context:

```
kubectl config use-context
```

To see your configuration, enter this command:

```
kubectl config view
```

