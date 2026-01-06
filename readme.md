# Lab : Déploiement Spring Boot sur Kubernetes

![Architecture](img/1.png)

Objectifs pédagogiques
À la fin de ce lab, l'étudiant est capable de :
Conteneuriser une application Spring Boot avec Docker.
Créer les manifests Kubernetes de base : Deployment et Service.
Déployer l'application sur un cluster Kubernetes local (par exemple Minikube).
Exposer l'API Spring Boot vers l'extérieur du cluster.
Vérifier le fonctionnement et observer les pods.



Une petite API REST Spring Boot expose un endpoint /api/hello qui retourne un message JSON.
Objectif : déployer cette API sur Kubernetes et l'exposer via un Service de type NodePort.

![Vue d'ensemble](img/2.png)



Pré-requis techniques
Java 17 ou 21 installé.
Maven installé.
Docker installé et en fonctionnement.
Minikube ou autre cluster Kubernetes local (kind, k3d, etc.).
kubectl configuré pour accéder au cluster.
Les exemples ci-dessous utilisent Minikube.




1. Structure minimale
Créer un projet Maven avec le groupe com.example et l’artifact demo-k8s.
Exemple de pom.xml simplifié :
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
                             http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <groupId>com.example</groupId>
    <artifactId>demo-k8s</artifactId>
    <version>0.0.1-SNAPSHOT</version>
    <name>demo-k8s</name>
    <description>Demo Spring Boot on Kubernetes</description>

    <properties>
        <java.version>17</java.version>
        <spring.boot.version>3.3.0</spring.boot.version>
    </properties>

    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>
    </dependencies>

    
        <plugins>
            <plugin>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-maven-plugin</artifactId>
            </plugin>
        </plugins>
    
</project>
2. Classe principale
src/main/java/com/example/demok8s/DemoK8sApplication.java :
package com.example.demok8s;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class DemoK8sApplication {
    public static void main(String[] args) {
        SpringApplication.run(DemoK8sApplication.class, args);
    }
}
3. Contrôleur REST
src/main/java/com/example/demok8s/api/HelloController.java :
package com.example.demok8s.api;

import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

import java.util.Map;

@RestController
public class HelloController {

    @GetMapping("/api/hello")
    public Map<String, String> hello() {
        return Map.of(
                "message", "Hello from Spring Boot on Kubernetes",
                "status", "OK"
        );
    }
}
4. Configuration de port
src/main/resources/application.properties :
server.port=8080
Test local (optionnel)
Dans le dossier du projet :
mvn spring-boot:run
Puis appeler :
curl http://localhost:8080/api/hello





Étape 2 – Création de l'image Docker

![Docker](img/3.png)

1. Construction du JAR
mvn clean package -DskipTests
Le JAR se trouve en général dans target/demo-k8s-0.0.1-SNAPSHOT.jar.
2. Dockerfile
Créer un fichier Dockerfile à la racine du projet :
FROM eclipse-temurin:17-jdk-alpine

WORKDIR /app

COPY target/demo-k8s-0.0.1-SNAPSHOT.jar app.jar

EXPOSE 8080

ENTRYPOINT ["java","-jar","app.jar"]
3. Construction de l’image
Donner un nom à l’image, par exemple demo-k8s:1.0.0 :
docker build -t demo-k8s:1.0.0 .
4. Test de l’image en local (optionnel)
docker run -p 8080:8080 demo-k8s:1.0.0
Puis :
curl http://localhost:8080/api/hello





Étape 3 – Préparation de Minikube

![Minikube](img/4.png)

1. Démarrage du cluster
minikube start
2. Utilisation de l’image Docker locale avec Minikube
Avec Minikube, une pratique simple consiste à construire l’image dans l’environnement Docker de Minikube :
eval $(minikube docker-env)
docker build -t demo-k8s:1.0.0 .
À partir de ce moment, le cluster peut voir l’image demo-k8s:1.0.0.



Étape 4 – Création d’un namespace dédié
Créer un namespace pour ce lab, par exemple lab-k8s :
kubectl create namespace lab-k8s
Vérification :
kubectl get namespaces



Étape 5 – Manifest Kubernetes : Deployment
Créer un fichier k8s-deployment.yaml :
apiVersion: apps/v1
kind: Deployment
metadata:
  name: demo-k8s-deployment
  namespace: lab-k8s
  labels:
    app: demo-k8s
spec:
  replicas: 2
  selector:
    matchLabels:
      app: demo-k8s
  template:
    metadata:
      labels:
        app: demo-k8s
    spec:
      containers:
        - name: demo-k8s-container
          image: demo-k8s:1.0.0
          imagePullPolicy: IfNotPresent
          ports:
            - containerPort: 8080
          env:
            - name: APP_MESSAGE
              value: "Hello from Kubernetes Deployment"
          readinessProbe:
            httpGet:
              path: /api/hello
              port: 8080
            initialDelaySeconds: 10
            periodSeconds: 5
          livenessProbe:
            httpGet:
              path: /actuator/health
              port: 8080
            initialDelaySeconds: 20
            periodSeconds: 10
Remarque : pour la livenessProbe qui appelle /actuator/health, l’endpoint Actuator doit exister (dépendance spring-boot-starter-actuator + configuration). Sinon, retirer la livenessProbe ou la pointer vers /api/hello.
Application du manifest
kubectl apply -f k8s-deployment.yaml
Vérification des pods
kubectl get pods -n lab-k8s
kubectl describe deployment demo-k8s-deployment -n lab-k8s



Étape 6 – Manifest Kubernetes : Service (NodePort)
Pour exposer l’application vers l’extérieur du cluster, créer un Service :
Fichier k8s-service.yaml :
apiVersion: v1
kind: Service
metadata:
  name: demo-k8s-service
  namespace: lab-k8s
  labels:
    app: demo-k8s
spec:
  type: NodePort
  selector:
    app: demo-k8s
  ports:
    - name: http
      port: 8080        # port du service dans le cluster
      targetPort: 8080  # port du container
      nodePort: 30080   # port exposé sur le noeud (entre 30000 et 32767)
Application du Service :
kubectl apply -f k8s-service.yaml
Vérification :
kubectl get svc -n lab-k8s



Étape 7 – Test d'accès à l'API via Kubernetes

![Test API](img/5.png)
