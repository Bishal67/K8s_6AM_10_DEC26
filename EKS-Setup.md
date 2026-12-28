Step 1: Create EKS Cluster

eksctl create cluster --name=myEKScluster01  --region=ap-southeast-2 --zones=ap-southeast-2a,ap-southeast-2b --without-nodegroup

eksctl utils associate-iam-oidc-provider --region ap-southeast-2 --cluster myEKScluster01 --approve

eksctl create nodegroup --cluster=myEKScluster01 --region=ap-southeast-2   --name=myEKScluster01-ng-private                    --node-type=m7i-flex.large --nodes-min=2 --nodes-max=3 --node-volume-size=20 --managed --asg-access --external-dns-access --full-ecr-access --appmesh-access --alb-ingress-access --node-private-networking




eksctl create nodegroup --cluster=observability1 --region=us-west-2   --name=observability1-ng-private                    --node-type=m7i-flex.large --nodes-min=2 --nodes-max=3 --node-volume-size=20 --managed --asg-access --external-dns-access --full-ecr-access --appmesh-access --alb-ingress-access --node-private-networking


For Delete  K8S Cluster ( EKS on AWS) 

eksctl delete cluster --name my-eks-cluster01  --region us-east-1
