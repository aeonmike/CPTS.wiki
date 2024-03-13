# Install Trivy Rocky Linux


## Add Trivy repository

```
cat <<EOF | sudo tee /etc/yum.repos.d/trivy.repo
[trivy]
name=Trivy repository
baseurl=https://aquasecurity.github.io/trivy-repo/rpm/releases/$releasever/$basearch/
gpgcheck=0
enabled=1
EOF
```
## Update repo and install

```
{
dnf -y update 
dnf -y install trivy
}
```
# Usage

## Scan an Image
```
trivy image imagename
```
## Scan an Image with Summry: HIGH, CRITICAL
```
trivy image --severity HIGH,CRITICAL image_name
```
```
trivy image -f json -o results.json image_name
```

## Scan a Folder

```
trivy fs --security-checks vuln,config   Folder_name_OR_Path
```

## Scan github REPO
```
trivy repo repo-url
```
## Scan Kubernetes cluster

```
trivy k8s --report summary cluster

``````

# Trivy HTML report plugin

Installing the plugin requires a "git" package

## Install git before plugin install

```
dnf -y install git
```

```
trivy plugin install github.com/fatihtokus/scan2html
```

## Example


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
