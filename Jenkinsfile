pipeline {
    agent any

    stages {

        stage('Verify Cluster') {
            steps {
                withCredentials([file(credentialsId: 'kubeconfig', variable: 'KUBECONFIG_FILE')]) {
                    sh '''
                    export KUBECONFIG=$KUBECONFIG_FILE
                    kubectl get nodes
                    '''
                }
            }
        }

        stage('Install NGINX Ingress') {
            steps {
                withCredentials([file(credentialsId: 'kubeconfig', variable: 'KUBECONFIG_FILE')]) {
                    sh '''
                    export KUBECONFIG=$KUBECONFIG_FILE

                    kubectl apply -f ingress-nginx.yaml
                    '''
                }
            }
        }

        stage('Install Cert Manager') {
            steps {
                withCredentials([file(credentialsId: 'kubeconfig', variable: 'KUBECONFIG_FILE')]) {
                    sh '''
                    export KUBECONFIG=$KUBECONFIG_FILE

                    kubectl apply -f cert-manager.yaml
                    '''
                }
            }
        }

        stage('Create ClusterIssuer') {
            steps {
                withCredentials([file(credentialsId: 'kubeconfig', variable: 'KUBECONFIG_FILE')]) {
                    sh '''
                    export KUBECONFIG=$KUBECONFIG_FILE

                    kubectl apply -f issuer/clusterissuer.yaml
                    '''
                }
            }
        }

        stage('Verify') {
            steps {
                withCredentials([file(credentialsId: 'kubeconfig', variable: 'KUBECONFIG_FILE')]) {
                    sh '''
                    export KUBECONFIG=$KUBECONFIG_FILE

                    kubectl get pods -n ingress-nginx
                    kubectl get pods -n cert-manager
                    kubectl get clusterissuer
                    '''
                }
            }
        }
    }
}
