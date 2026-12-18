#### Kubernetes K8S ####


1) monoletic services --> unable to mangae and running in a single big application  (e.g -  )

2) Microservices --> easy to manage and eash services running seaprately 



		NOde -- server 
		Multinode -- Cluster (multiserver) more than one server.

		POD -- inside pod docker container is running 


In k8s there are 2 nodes 
 
 1) Master node - Manger 

 		1. API Server                - api is communicater in cluster. communication gatway (TL)
 		2. Scheduler 			    - scheduler is scdule conatiner in worker node (HR)
 		3. Etcd				    - etcd is store meta data and configuration data.
 		4. controllar manager  	    - controller mannger is to check all services is working or not. (PM)	

 2) worker node - worker

 		1. kubelet 		   - kublet is checking pod is working & send information to Api server. (manger)
 		2. kube-proxy          - to access inside service from the outside 
 		3. conatiner runtime   -

 Note -- All docker conatiner is rinning in the worker node
      -- Inside the pod docker conatiner is running.



Create Create a config.yaml file:

			
			kind: Cluster
			apiVersion: kind.x-k8s.io/v1alpha4
			nodes:
			  - role: control-plane
			    image: kindest/node:v1.33.1
			  - role: worker
			    image: kindest/node:v1.33.1
			  - role: worker
			    image: kindest/node:v1.33.1



kind create cluster --config config.yaml --name tws-kind-cluster

	CMD:-
	
		kubectl get nodes
		kubectl cluster-info
		kubectl apply -f --name test-kind-cluster --config config.yml
		kind delete cluster --name test-kind-cluster
		kubectl get ns
		kubectl get pods -n kube-system	

		kubectl scale deployment/nginx-deployment -n sairajnew --replicas=5   ## for replicas 


Note - if masternode is down then application will goes down or not.
      
      	- application will not affected cuz application is run on worker node.


###  docker container ---> pod ---> deployment ---> service ---> user access
       

### default schedular assigned pod to where run node..


### replicaset --- create repliacs

### statefulset --- numbering as pod (1--10)



	kubectl create secret docker-registry harbor-secret \
  --docker-server=harbor.idigicloudtech.com \
  --docker-username=build-user \
  --docker-password=Build-User123 \
  --docker-email=sairaj.n@idigicloudtech.com\
  -n dev



	  kubectl get svc -n dev

	  kubectl get pods -n dev -o wide

	  kubectl rollout restart loan-sight-frontend-9658b644-z79nk -n dev



====================================================================================================================================================

Container --> pod --> node --> cluster

kind create cluster --name demo --config=config.yml



kind create cluster --name "sairaj"

kind get clusters

kind delete cluster --name "sairaj"


kubectl config get-contexts --- to see cluster 


kubectl config use-context kind-sairaj 


kubectl apply -f app-deployment.yaml




kubectl rollout undo deployment/nginx-deployment = its used for rollout previous version of u r application..





=====================================================================================================================================================

Kubernetes K8S


  # Pod
  		kubectl get pods
  		kubectl get pods -o wide
  		kubectl describe pod nginx-pod
  		kubectl logs nginx-pod
  		kubectl exec -it nginx-pod -- bash

-------------------------------------------------------------------------------------------------

 # ReplicaSets

 		kubectl get rs
 		kubectl scale rs nginx-rs --replicas=5


-------------------------------------------------------------------------------------------------



 # Deployment

 		kubectl get deployments
 		kubectl scale deployment nginx-deployment --replicas=5
 		kubectl get pods


 	# Rolling Update

 		kubectl set image deployment/nginx-deployment nginx-container=nginx:1.28
 		kubectl rollout status deployment/nginx-deployment
 		kubectl get pods
 		kubectl describe deployment nginx-deployment

 	# Rollback Deployment

 		kubectl rollout history deployment/nginx-deployment
 		kubectl rollout undo deployment/nginx-deployment
 		kubectl describe deployment nginx-deployment

 	# Deployment Restart

 		kubectl rollout restart deployment/nginx-deployment
 		kubectl get pods

-------------------------------------------------------------------------------------------------


 # Services

 		ClusterIP
 		NodePort
 		LoadBalancer
 		ExternalName



 	# ClusterIP

 		create deployment & ClusterIP Service yml

 		kubectl apply -f nginx-clusterip.yaml
 		kubectl get services
 		kubectl describe service nginx-clusterip
 		kubectl get endpoints nginx-clusterip

 	you will see as per the replicas ip



 	# Nodeport

 		Create nodeport service yml

 		kubectl apply -f nginx-nodeport.yaml
 		kubectl get svc
 		kubectl get nodes -o wide
 		kubectl port-forward service/nginx-nodeport 8080:80

 	you will use ip and port in browser to see like (192.168.100.191:80)



 	# LoadBalancer


 	# ExternalIP

-------------------------------------------------------------------------------------------------

  # Namespace

  	kubectl create namespace dev
  	kubectl get ns
  	kubectl get pods -n dev

-------------------------------------------------------------------------------------------------


  # Labels and Selectors

  	Labels = Assign information to resources.
		Selectors = Find resources using that information.


		For example, suppose your company has multiple applications:
		- Frontend
		- Backend
		- Database

		labels:
		  app: frontend
		  environment: dev

		 labels:
		    app: backend
		    environment: dev

		labels:
		  app: database
		  environment: production

*	app = lable 

	#	kubectl get pods --show-labels


	Selecter

			For example, suppose you have 10 Pods:
			- 4 frontend Pods
			- 3 backend Pods
			- 3 database Pods

		kubectl get pods -l app=frontend

		kubectl get pods -l app=backend

		kubectl get pods -l app=database


		kubectl label pod backend-pod team=devops  { for to add label }



-------------------------------------------------------------------------------------------------


  # ConfigMap

  		To store non-sensitve data

			apiVersion: v1
			kind: ConfigMap
			metadata:
			  name: app-config
			data:
			  APP_ENV: "dev"
			  DB_HOST: "localhost"
			  DB_PORT: "5432"
			  APP_NAME: "my-application"


	kubectl get configmaps or kubectl get cm

	kubectl describe configmap app-config


-------------------------------------------------------------------------------------------------

  # Secrets

   		To store sensitive data {Db_username, DB_Password, apikey, token,}


   				apiVersion: v1
				kind: Secret
				metadata:
				  name: db-secret
				type: Opaque
				stringData:
				  DB_USERNAME: admin
				  DB_PASSWORD: MyPassword123


		kubectl get secrets
		kubectl describe secret db-secret
		kubectl exec -it "pod name" -- printenv DB_PASSWORD
		kubectl exec -it "pod name" -- bash


	* How can you use a Secret inside a Pod?
		We can use:
		1. envFrom with secretRef.
		2. secretKeyRef for individual keys.
		3. Volume mounts.

-------------------------------------------------------------------------------------------------

  # Ingress

  		Ingress Controller

  			- NGINX Ingress Controller.
				- AWS Load Balancer Controller.
				- Traefik.
				- HAProxy Ingress Controller.


		A. Host-based routing

				app.example.com
				api.example.com

					
		                  Internet
		                     |
		              Ingress Controller
		                     |
		              Host-based Rules
		                /         \
		               /           \
		    app.example.com    api.example.com
		           |                  |
		    Frontend Service    Backend Service
		           |                  |
		     Frontend Pods       Backend Pods

----------x----------x----------x---------x---------x----------x----------

		B. Path-based routing


			myapp.example.com/frontend
			myapp.example.com/backend



						       Internet
	                    |
	             myapp.example.com
	                    |
	             Ingress Controller
	                    |
	              Path-based Rules
	                 /       \
	                /         \
	          /frontend      /backend
	              |             |
	       Frontend Service  Backend Service
	              |             |
	        Frontend Pods    Backend Pods

----------x----------x----------x---------x---------x----------x----------


		kubectl get ingress
		kubectl get ingressclass


-------------------------------------------------------------------------------------------------

	 # PV And PVC

	 		PV - actual storage
	 		PVC - request to use that storage.


	 		kubectl get pv
	 		kubectl get pvc
	 		kubectl describe pv "name"
	 		kubectl describe pvc "name"
	 		kubectl get storageclass


-------------------------------------------------------------------------------------------------

	 # StatefulSets

	 			manage a stateful application 

	 			you have 3 pods -- mysql-1, mysaql-2, mysql-3

	 				Even if mysql-1 gets deleted, Kubernetes recreates it with the same name: mysql-1.

	 			*	if you have scale the deployment automatically scale the pvc. but you will scale down the vpc will not scale down.


	 			kubectl get stateful set
	 			kubectl scale statefulset nginx-stateful --replicas=5


-------------------------------------------------------------------------------------------------


	# DaemonSet

				insure each pod is run on every node.

			kubectl get daemonset /ds
			kubectl get pod -o wide
			kubectl describe ds nginx-daemonset

-------------------------------------------------------------------------------------------------

	# Jobs and CronJobs

			kubectl get job
			kubectl get cronjob


-------------------------------------------------------------------------------------------------

  # Probs

  		There 3 probs in k8s

	  			livenessprob
	  			Radinesprob
	  			Startup

  		Livenessprob - is checking application is live & restart the if failure.

  		Radinesspron - is chekcing appliction is ready to serve traffic. and removes it from ready Service endpoints when it fails.

  		startup - is checking application is in start.



-------------------------------------------------------------------------------------------------
	
	# Kubernetes Autoscaling (HPA, VPA and Cluster Autoscaler)


			HPA  { horizoontal pod autoscalling }

					HPA automatically increases or decreases the number of Pods based on metrics.


					kubectl get hpa
					kubectl get pod

		  VPA  { Vertical pod autoscalling }

		  		VPA automatically adjusts the CPU and memory resource requests of containers based on their observed resource usage.

		  			kubectl get vpa
		  			kubectl top pod

		  Autoscaler 

		  		Cluster Autoscaler automatically increases or decreases the number of worker nodes.


-------------------------------------------------------------------------------------------------

	# Kubernetes Scheduling: NodeSelector, Node Affinity, Taints and Tolerations


		NodeSelector 

				NodeSelector is the simplest way to schedule a Pod on a particular node using node labels.

				kubectl get node --show-labels

				kubectl label node "node name" app=frontend

				kubectl label node "node name" app=backend

				kubectl get pod -o wide


		Node Affinity 

				It allows you to define more flexible scheduling rules.

				Schedule Pods on nodes having environment=production.
				Schedule Pods on nodes having storage=ssd.


					kubectl label "node name" environment=production
					kubectl label node "node name" storage=ssd


					kubectl label node demo-worker2 environment=development
					kubectl label node demo-worker2 storage=hdd

	 	Taint  

				A taint is applied to a node to prevent Pods without matching tolerations from being scheduled there.
	 				
	 				kubectl taint node "node name" app=database:NoSchedule

	 	Tolerations

	 			Tolerations allow a Pod to be scheduled on a node that has a matching taint.
 						 
-------------------------------------------------------------------------------------------------


	 # Kubernetes RBAC (Role, ClusterRole, RoleBinding and ClusterRoleBinding)


	 			






