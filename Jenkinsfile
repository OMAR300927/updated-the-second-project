pipeline {
    agent any
    stages{
        stage('Checkout') {
            steps {
                git 'https://github.com/OMAR300927/updated-the-second-project.git'
            }
        }

        stage('Build and push the image') {
            steps {
                    script {
                        docker.withRegistry('https://index.docker.io/v1/', 'dockerhub') {
                        def image = docker.build("omarsa999/mysecondimage:${BUILD_NUMBER}", "./htmlpage")
                        image.push()
                        image.push("latest")
                    }
                }
            }
        }

        stage('Deploy K8s cluster with ansible') {
            steps {
                sshagent(['ansible-vm']) {
                    sh 'ansible-playbook -i inventory.ini apply-cluster.yml -vvv'
                }
            }
        }
    }
}
