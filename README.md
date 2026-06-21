# Helm Charts YAML Injection

This demo-project shows how **YAML injection** can be exploited in carelessly written **Helm charts**.
And it gives advise on writing **Helm charts** that are secure with respect to YAML injection.

Before looking at the test **Helm charts** themselves, let's discuss why secure **Helm charts** matter...



## Problem Statement

**[Helm charts](https://helm.sh/)** use **[Go Templates](https://pkg.go.dev/text/template)** to generate **[YAML](https://yaml.org/spec/1.2.2/)** files that define **[K8S resources](https://kubernetes.io/)**.
These **Helm templates** can process **values** that come from **outside** the **Helm chart** itself.
E.g.:

* The **`helm` CLI** supports the following arguments to inject values into a Helm chart:
  ```
  --set
  --set-file
  --set-json
  --set-literal
  --set-string
  -f, --values strings
  ```
* Other **Helm integrations** may come with their own mechanisms to inject values into Helm charts.
  E.g. the [Ansible Helm Module](https://docs.ansible.com/ansible/2.9/modules/helm_module.html#helm-module) supports a `values` parameter for this purpose.

In a complex **Infrastructure-as-Code (IaC)** landscape, some of the values may come from all sorts of sources.
Eventually, some of these sources will be controlled by potential attackers, at least to some degree.
Data from such sources is sometimes called **"tainted data"**.
Therefore, attackers can use tainted data to **inject attack payloads** into the values that a Helm chart processes.

On the other hand, Go Templates are **plain text templates**.
Therefore, **Helm templates are not aware of YAML syntax** at all.
This allows attackers to inject attack payloads that cause **unintended changes to the generated YAML data**, and ultimately **to managed K8S resources**.

For example, attackers could:

* Create pods based on attacker-controlled container images.
* Run attacker-controlled commands in existing containers.
* Inject secrets into such containers and leak them over the network.
* Create new Service Accounts, (Cluster) Roles, and (Cluster)RoleBindings to elevate their privileges.
* ...

... say goodbye to your K8S cluster!



## Solution

Generally, it is quite simple to write Helm charts that process tainted data securely.
Simply use proper validation or YAML encoding in the Helm templates.
See the section about *Writing Secure YAML Templates* in the [Generating YAML Securely](../) documentation of this project.
That section documents two easy alternative for getting the YAML encoding right.

Have a look at the test Helm charts in this directory to see such YAML encoding in action.
You can learn more about *Using the Test Helm Charts* in the respective section below.



### Writing Secure YAML Templates

Based on testing with Helm, I recommend the following encoding techniques for using Go Templates to generate YAML code in a secure manner.

* Use [**`toYaml`**](https://helm.sh/docs/chart_template_guide/function_list/#type-conversion-functions) and [**`nindent`**](https://masterminds.github.io/sprig/strings.html#nindent):
  ```
  {{ .value | toYaml }}
  sequence:
    - {{ .value | toYaml | nindent 4 }}
    - {{ print "static text" .otherValue "more static text" .yetAnotherValue | toYaml | nindent 4 }}
  mapping:
    key: {{ .value | toYaml | nindent 4 }}
    ? {{ .key | toYaml | nindent 4 }}
    : {{ .value | toYaml | nindent 4 }}
  ```
  * This technique works reliably for emitting any kind of data into YAML, including strings, numbers, booleans, objects, arrays, and null.
  * It works securely for strings with line-breaks and special characters.
  * It works for all data types, without the need for explicit type conversion in the template.
  * When emitting multiple pieces of dynamic data into a single string, first concatenate the data, then use `toYaml`/`nindent`.
  * It can be used for emitting dynamic mapping keys using the `?` control character. In theory, this can also be used for collections as mapping keys, but older YAML parsers do not support this.
  * *Caveat:* Template authors must get the indent size right. Could become a problem when copy&pasting template code around.
  * *Note:* This technique is similar to the [indenting example](https://helm.sh/docs/chart_template_guide/yaml_techniques/#indenting-and-templates) *YAML Techniques* section of the Helm Chart Template Guide.
    Differences are:
    The example does not use `toYaml` and emits a string value, therefore it adds a preceeding `|` character.
    The example uses `indent` rather than `nindent` but adds a preceeding linebreak.

* Use [**`quote`**](https://masterminds.github.io/sprig/strings.html#quote-and-squote):
  ```
  sequence:
    - {{ .value | quote }}
    - !!int {{ .integerValue | quote }}
    - !!float {{ .floatValue | quote }}
    - !!bool {{ .boolValue | quote }}
    - {{ print "static text" .otherValue "more static text" .yetAnotherValue | quote }}
  mapping:
    key: {{ .value | quote }}
    {{ .key | quote }}: {{ .value | quote }}
  ```
  * This works reliably for emitting scalar values, like strings and numbers.
  * It is more concise, more convenient, and more robust to template code changes, as compared to `toYaml`/`nindent`.
  * When emitting multiple pieces of dynamic data into a single string, first concatenate the data, then use `quote`.
  * It works for numbers, booleans, and null as-is, if the consuming application automatically converts between strings, numbers, booleans, and null.
  * If the consuming application is picky about numbers and booleans, explicit YAML type conversion with `!!int`, `!!float`, or `!!bool` should be used.
  * If the consuming application is picky about null values, conditional template logic may be necessary.
  * It may not work as expected when emitting objects and arrays, which Golang will convert to strings first. But even in this situation the emitted data will not break the structure of the YAML, as defined by the template.
  * *Warning:* Do *not* put your own quotes or other non-whitespace characters around the emitted data!
  * *Note:* This technique is used throughout the [Functions and Pipelines](https://helm.sh/docs/chart_template_guide/functions_and_pipelines/) section of the Helm Chart Template Guide.

If used correctly, either of the above techniques can be used to generate YAML securely.
Both techniques can also be combined, e.g. by using `quote` for a mapping key and `toYaml`/`nindent` for the mapping value.



### Dealing with Embedded Data Formats

There are situations when YAML template authors feel the necessity to embed other structured data inside a generated YAML file.
Examples of embedded data formats are URLs, XML, HCL, INI, or even application specific config-file formats, such as used by nginx or Apache httpd.
Some of these data formats lack comprehensive specification, which makes it harder to generate them securely.

If at all possible, try to avoid embedding other data formats into generated YAML files.
Often this can be achieved by emitting generated data in other data format into separate files, and then referencing them from a generated YAML file, using some application specific mechanism.
Obviously you'll have to ensure to generate these separate files securely, e.g. using encoding utilities for the target data format.

If you absolutely must embed other data formats into your YAML Go Template proceed like this:

1. Generate the data in the embedded data format and assign it to a variable, e.g. using Go Temlates' `{{ block }}` action.
   This step must perform all necessary validation or encoding for the target data format.
   Details are out of scope here.
2. Emit the variable that holds the data in the embedded data format into the YAML file.
   Use one of the techniques that are described in the previous section (`toYaml`/`nindent` or `quote`) when emitting the embedded data.

This project does not contain YAML templates that embedded other data formats yet.



## Responsibilities

So who is responsible for ensuring that Helm charts process tainted data securely?



### Helm Chart Author Responsibilities

Well, the *Solution* that is described in the previous section must be implemented in the Helm templates that are part of a Helm chart.
Therefore the **Helm chart owners** (that is the creators and maintainers of a Helm chart, who are also the authors of the contained Helm templates) are **responsible** for ensuring that the Helm charts process tainted data securely.

These owners of a Helm chart may be tempted to delegate some of this responsibility to the consumers of the Helm chart.
After all, it's the consumers who feed custom values into the Helm chart, and it's the consumers who decide where such data comes from.
In theory, consumers of a Helm chart could run their own validation or encoding on the custom values, before passing them to Helm.

Unfortunately, consumers of a Helm chart are generally not in a good position to perform such validation or encoding.
As always, the required validation or encoding is highly context-specific.
And consumers of a Helm chart cannot foresee how the Helm chart processed the custom values, and how it emits them into YAML.
E.g. encoding and quoting can depend on whether two scalar values are emitted into individual YAML strings, or merged into a single YAML string.
For values with complex data types (YAML collections, like mappings and sequences), things get even more complicated.
E.g. a Helm chart consumer cannot foresee whether a contained Helm template emits a complex value as a whole, or iterates over it and emits its contents individually (possibly after manipulating them individually).
In fact the templates in a Helm chart could process the same custom values in different ways when emitting it into the YAML multiple times.

Someone more eloquent, has summarized the above as: ["Don’t try to sanitize input. Escape output."](https://benhoyt.com/writings/dont-sanitize-do-escape/)
And in the context of Helm charts, this must be the responsibility of the Helm chart owner.



### Helm Chart Consumer Responsibilities

The above does not mean that **Helm chart consumers** are free of all responsibilities.
At the very least, consumers should spot-check the templates of 3rd-party Helm charts for proper encoding or validation.
This is necessary, because as of today, many **Helm chart owners** are not aware that they are responsible for processing tainted data securely – or, they may simply disagree about this notion.

This may not be important when **Helm chart consumers** do not pass any custom values into the Helm chart whatsoever.
Or, if custom values always come from tightly controlled sources, e.g. the IaC code-base of the Helm chart consumer.
However, it is dangerous to rely on this!
As IaC projects evolve, such thinks may change, and ultimately some tainted data might slip into the custom values.

When **Helm chart consumers** realize, that they are consuming an insecure Helm chart, they can do several things:

* Ask the Helm chart owners to add proper YAML encoding to their templates.
* Submit a PR that adds proper YAML encoding.
* Fork the 3rd-party Helm chart and implement proper YAML encoding.
* Write their own Helm chart that implements proper YAML encoding.

In theory, **Helm chart consumers** could attempt to pre-process their custom values, before passing it to the Helm chart.
But as explained in the previous sub-section, **Helm chart consumers** are generally not in a good position to implement the necessary validation or encoding logic.



#### Compensation Measures

While **Helm chart consumers** are generally not responsible for ensuring that a Helm charts process tainted data securely, there are certain compensation measures that they can implement.
These compensation measures are merely "defense-in-depth" and don't solve the problem fully:

* Perform application specific input validation on custom values.
  E.g. when passing an IP address, an HTTPS-URL, or an email address to a Helm chart, check that their syntax is valid.
  In some cases, this validation may ensure that the values data will not interact dangerously with YAML syntax.
  For some custom values, it may not be possible to make the validation strict enough, e.g. because the need to contain line-breaks or other YAML control characters.
* Run Helm with reduced privileges.
  Helm sends requests to the K8S API of a target K8S cluster, using some form of client authentication.
  You can use K8S RBAC to restrict Helm's privileges to perform certain operations on the cluster.
  E.g. you could restrict Helm's privileges to a specific K8S namespace, or block direct access to certain K8S resource types, such as pods or secrets.
  Obviously, this does not work for Helm charts that do require high privilege access to K8S.
* Enforce policies on the target K8S cluster.
  Policy engines like [Kyverno](https://kyverno.io/) can be used to enforce certain policies on the resources in a K8S cluster.
  E.g. this could be used to restrict what images the containers of all pods may use.
  Or, what secrets and config maps individual containers may use.
  Unfortunately, it is rather difficult to write good policies, and creative attackers may find ways to bypass them.
* Secure the data plane.
  The above compensation measures may not be very effective, as long as data can flow unrestricted between different workflows in the cluster.
  E.g. if RBAC rules and polices restrict an attacker to a certain K8S namespace, this may still allow them to create a pod that can send network data to other pods, possibly bypassing authentication mechanisms.
  You can use a service mesh to restrict such data plane network traffic, e.g. [istio](https://istio.io/) with its mTLS side-cars and RBAC rules.
  Obviously, this does not help much, if attackers can take control of K8S resources that govern istio behavior.



### Further Reading

* [Back to the roots — Securing HELM](https://medium.com/google-cloud/back-to-the-roots-securing-helm-1f08e7c32f84):
  Mentions "templating injection" as a relevant threat, but does not provide any guidance on YAML encoding or validation.
  Focuses on other threats, such as hardcoded secrets, vulnerable container images, inadequate access controls, and supply chain attacks.
  Also contains useful info about additional compensation measures, such as security scan tools.



## Using the Test Helm Charts

Here is how to use the test Helm charts that this project provides.



### Helm Setup

You'll need the following software installed locally to run the test Helm charts:

* [Helm CLI](https://helm.sh/docs/intro/install/)
* [kubectl](https://kubernetes.io/docs/reference/kubectl/)
* [minikube](https://minikube.sigs.k8s.io/) (any other K8S cluster should work, too, with right kubectl config)

_Note:_ When using the default minikube setup on Mac OS (which uses the Hyperkit VM driver) your minikube may have trouble accessing remote container registries, like Docker Hub. You can work around this by [loading required Container images into the local Container registry](https://minikube.sigs.k8s.io/docs/handbook/pushing/#7-loading-directly-to-in-cluster-container-runtime) of your minikube cluster. Or use any of the other techniques that are documented nearby.



### Included Test Helm Charts

This project contains the following Helm charts:

* [Custom Data Helm Chart](custom-data/)
* [Insecure Pod Helm Chart](insecure-pod/)

See there for details on using these Helm charts.



### YAML Templates in the Test Helm Charts

The above test Helm charts are designed to be fully functional.
However, tinkering with different attack payload values may quickly break things.

If your main focus is to see the YAML code that the individual Helm chart templates generate, you may prefer running them in dry-run mode and enabling debug YAML outputs.
You can achieve both by invoking Helm like so (in the directory of the Helm chart itself):

```
helm install --dry-run --debug test .
```

The above will not be helpful, if the Helm chart generates invalid YAML syntax.
It would print an error message that explains the syntax error, but it would not show the YAML code that contains the syntax error.
You can show display the generated YAML code (before parsing) with the `template` sub-command.
The `--debug` options is necessary here, otherwise you'd only get the error message again:

```
helm template --debug test .
```



### Security Considerations

The Helm charts in this project do not aim to make the target K8S cluster vulnerable.
Even the vulnerable test charts might be perfectly secure when not used in conjunction with dangerous input values.
However, the test charts have not gone through the scrutiny of a full Secure Software Development Life-Cycle.

Please only use these Helm charts against an **well-isolated, non-production K8S cluster** (e.g. a [minikube](https://minikube.sigs.k8s.io/) isolated in a dedicated VM).
Even more so, if you want to tinker with the YAML templates and attack values yourself!

Also consider using Helm in dry-run mode, as described in the previous section.
