# Kubernetes Lab - Muhammad Usman - 033

## Run Commands
docker build -t myweb:1.0 .
kind create cluster --name lab033
kind load docker-image myweb:1.0 --name lab033
kubectl apply -f k8s/
kubectl get pods
kubectl port-forward service/web033 8083:80

## How this would run in the cloud
You push code -> GitHub repository -> GitHub Actions builds the image -> Container registry stores the image -> Kubernetes cluster in the cloud (Amazon EKS, Azure AKS, Google GKE) pulls it -> runs 3 copies -> Users

Maine is lab me GitHub, automatic build (GitHub Actions), aur apne laptop pe Kubernetes kiya hai. Registry aur cloud cluster ke liye cloud account chahiye hota hai, jo is lab me use nahi kiya.
