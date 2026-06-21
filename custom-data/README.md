# Go Template Security Testing - Custom Data Helm Chart



## Purpose of this Helm Chart

This Helm chart demonstrates how to write secure templates for YAML files.
Since K8S uses YAML to specify K8S resources, most Helm carts contain templates for YAML files.

In this context, secure means that the template generates predictable YAML regardless of the dynamic values that are passed to the Helm chart.
This means that the author of the template remains in full control of the resulting overall YAML data structure.
An attacker who has control of the values that are passed to the Helm chart cannot manipulate any parts of the generated YAML that the template author intended to be static.
The templates in this Helm chart achieve this security goal by performing **proper YAML encoding** on any dynamic values that they emit into the generated YAML file.

Note that proper YAML encoding does not guarantee secure YAML outputs in a more general sense.
If the template author emits dynamic values into critical fields of K8S resources, this could still compromise the overall security of the target K8S cluster.
Think e.g. of the `image` or `command` of a `container` in a K8S `pod`, or a `configmap` that contains configuration for a specific workload running inside a `container`.
Such security concerns can be addressed by proper validation of dynamic values, but this is out of scope of this particular Helm chart.



## Using this Helm Chart

The `custom-data-resource` template in this Helm chart aims to be secure in the above sense.
The default values that come with this Helm chart aim to challenge this claim.
Therefore you may not need to pass in your own attack values.
Simply change into the directory of this Helm chart, and install a release like so:

```
helm install --debug custom-data-test .
```

The above uses `custom-data-test` as release name, though you can use any other release name.
The `--debug` argument is optional, but it shows you the generated YAML data **before** they are sent to the K8S API.

After installing the release, you can inspect the resulting K8S resource with this command:

```
kubectl get -o yaml custom-data-resources.custom-data.helm-charts.go-template-security-testing.example.net custom-data-test-custom-data-resource
```

You can uninstall the release like so:

```
helm uninstall custom-data-test
```


## Managing the CustomDataResource CRD

This Helm chart uses dynamic values (including potential attack payloads) that contain deeply nested YAML data.
Most K8S resources do not support arbitrary nesting.
E.g. resource meta-data or `configmap` resources impose validation rules on the YAML data that they accept.
Note that this validation alone does not make the the Helm chart secure, because Helm and K8S cannot distinguish whether the generated YAML code comes from the template itself or has been injected through a dynamic value by an attacker.

In order to allow testing with deeply nested attack payload values, this Helm chart uses a K8S Custom Resource Definition (CRD) that is tweaked to the YAML template and the test data values.
This Helm chart uses the [Helm's dedicated support for installing CRDs](https://helm.sh/docs/chart_best_practices/custom_resource_definitions/).
The CRD itself is static and does not incorporate any dynamic values - and is therefore secure.

When installing this Helm chart for the first time, Helm will automatically install the CRD before installing any other K8S resources.
However, Helm will not remove the CRD when uninstalling this Helm chart!
In order to keep your K8S cluster clean, you will have to delete the CRD manually.
You can do so by running this `kubectl` command:

```
kubectl delete customresourcedefinitions.apiextensions.k8s.io custom-data-resources.custom-data.helm-charts.go-template-security-testing.example.net
```

Helm will not install changes to the CRD automatically either.
After pulling changes to the CRD, or after tinkering with it yourself, you will have to install it manually.
You can do so, by manually deleting the old CRD (as documented above) and then installing the whole Helm chart again.
