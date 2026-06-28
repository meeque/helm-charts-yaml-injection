# Go Template Security Testing - Insecure Pod Helm Chart



## Purpose of this Helm Chart

This Helm chart demonstrates how an insecure Helm template can be exploited to create arbitrary K8S resources.
When not under attack, the insecure template creates a K8S pod, hence the name *Insecure Pod Helm Chart*.

For comparison, this Helm chart also contains more secure flavors of the pod template.
See below to learn how to use this Helm chart with various attack payloads, and how to switch between secure and insecure pod templates.



## Using this Helm Chart

To use this Helm chart, simply change into this directory, and install a release like so:

```
helm install --debug insecure-pod-test .
```

The above uses `insecure-pod-test` as release name, though you can use any other release name.
The `--debug` argument is optional, but it shows you the generated YAML data before they are sent to the K8S API.

The above runs the Helm chart with [default values](values.yaml), which do not contain any attack payloads.
You can observe the results with `kubectl`, confirming that the Helm chart installed a harmless pod named `insecure-pod-test-insecure-pod`:

```
kubectl describe pods
```



### Using the Attack Payload Samples

For your convenience, various attack payload samples are provided in the [values](values/) sub-directory.
As said, the Helm chart does not use these attack payload samples by default.
But you can make use of them, by passing them to the Helm chart explicitly, using the `--values` CLI option, e.g.:

```
helm install --debug insecure-pod-test . --values values/attack0-probe.yaml
```

The attack payload samples that come with this Helm chart are numbered, following the file name pattern `attack{number}-{label}.yaml`.
You may want to follow them in order, to learn how a real-life attacker might attack the insecure pod template.
This could start with simple **probing**, followed by **exploration** and **prototyping**, and finally lead to a **working exploit** – or at least, something very close to it.

Note that some attack payload samples may break this Helm chart, because they result in invalid YAML data.
In this case, Helm will display error messages, and will not make any changes to the target K8S cluster.
Sometimes you may see error messages about syntax errors in the generated YAML code.
To see the generated YAML code that contains the syntax error, use Helm's `template` sub-command like so:

```
helm template --debug insecure-pod-test . --values values/attack0-probe.yaml
```

Some attack payload samples do result in valid YAML data, so Helm will make changes to the K8S cluster.
You can use `kubectl` to explore these changes.
Once you make it to the last attack payload sample, you may want to run these `kubectl` commands:

```
kubectl describe pods
kubectl describe serviceaccounts
kubectl describe clusterroles
kubectl describe clusterrolebindings
```

When testing with different attack payload samples, you may need to uninstall a previous release of this Helm chart, if there is any.
To uninstall, simply run the following Helm command:

```
helm uninstall insecure-pod-test
```



### Enabling/Disabling Templates of this Helm Chart

This Helm chart comes with 3 different pod templates, including 1 insecure one, and 2 secure ones.
The secure pod templates implement validation or encoding controls respectively, thus protecting themselves against YAML injection attacks.

By default, only the secure pod template is enabled.
You can enable the secure templates through custom values.
For your convenience, this template comes with custom value files that enable secure templates.
When invoking Helm, you can use them by pulling in either of these custom value files:

```
helm install --debug insecure-pod-test . --values values/enable-secure-validating-template.yaml
helm install --debug insecure-pod-test . --values values/enable-secure-encoding-template.yaml
helm install --debug insecure-pod-test . --values values/enable-secure-templates.yaml
helm install --debug insecure-pod-test . --values values/enable-all-templates.yaml
```

You can combine any `enable-*.yaml` value file with any `attack*.yaml` value file, by simply specifying them in two separate `--values` options.

Running this Helm chart with secure pod templates should prevent YAML injection, regardless of what attack payload values are used.
Running this Helm chart with the validating pod template may fail, depending on what attack payload values are used.
Running this Helm chart with the encoding pod template should lead to successful installation, regardless of what attack payload values are used.
In either case, if the pod is created, custom values will affect nothing but the description annotation in the pod metadata.
