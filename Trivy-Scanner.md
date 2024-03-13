
```
trivy image imagename

trivy fs --security-checks vuln,config   Folder_name_OR_Path

trivy image --severity HIGH,CRITICAL image_name

trivy image -f json -o results.json image_name

trivy repo repo-url

trivy k8s --report summary cluster

```

h2. Trivy HTML report plugin

```
trivy plugin install github.com/fatihtokus/scan2html
```

h2. Example


  # Scan  image
```
  trivy scan2html image alpine:latest interactive_result.html
```

  # Scan a local folder
```
  trivy scan2html config . interactive_result.html
```

# Scan github repo

```
  trivy scan2html repo URL interactive_result.html
```
