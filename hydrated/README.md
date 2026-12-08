# Manifest Hydration

To hydrate the manifests in this repository, run the following commands:

```shell
git clone https://github.com/cjcocokrisp/argo-workspace.git
# cd into the cloned directory
git checkout 34b42d0e407e041a33a8837f5345b8acf34bb8aa
helm template . --name-template scs-test-app --namespace scs-testing --set replicas=1 --include-crds
```
