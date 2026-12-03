pipeline {
    agent any

    stages {
        stage('Deploy To Kubernetes') {
            steps {
                withKubeCredentials(kubectlCredentials: [[caCertificate: '', clusterName: 'akkiekscluster', contextName: '', credentialsId: 'k8-token', namespace: 'webapps', serverUrl: 'https://063EAF62DD1C49A41923DAEC9E75535E.gr7.us-east-1.eks.amazonaws.com']]) {
                    sh "kubectl apply -f deployment-service.yml"
                    
                }
            }
        }
        
        stage('verify Deployment') {
            steps {
                withKubeCredentials(kubectlCredentials: [[caCertificate: '', clusterName: 'akkiekscluster', contextName: '', credentialsId: 'k8-token', namespace: 'webapps', serverUrl: 'https://063EAF62DD1C49A41923DAEC9E75535E.gr7.us-east-1.eks.amazonaws.com']]) {
                    sh "kubectl get svc -n webapps"
                }
            }
        }
    }
}
