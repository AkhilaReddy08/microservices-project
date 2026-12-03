pipeline {
    agent any

    stages {
        stage('Deploy To Kubernetes') {
            steps {
                withKubeCredentials(kubectlCredentials: [[caCertificate: '', clusterName: 'akkiekscluster', contextName: '', credentialsId: 'k8-token', namespace: 'webapps', serverUrl: 'ec2-13-220-160-113.compute-1.amazonaws.com']]) {
                    sh "kubectl apply -f deployment-service.yml"
                    
                }
            }
        }
        
        stage('verify Deployment') {
            steps {
                withKubeCredentials(kubectlCredentials: [[caCertificate: '', clusterName: 'akkiekscluster', contextName: '', credentialsId: 'k8-token', namespace: 'webapps', serverUrl: 'ec2-13-220-160-113.compute-1.amazonaws.com']]) {
                    sh "kubectl get svc -n webapps"
                }
            }
        }
    }
}
