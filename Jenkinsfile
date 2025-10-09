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
                withCredentials([sshUserPrivateKey(credentialsId: 'ansible_vm', keyFileVariable: 'SSH_KEY', usernameVariable: 'SSH_USER')]) {
                    sh '''
                        @echo off
                        setlocal enabledelayedexpansion

                        wsl ssh -o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null %SSH_USER%@192.168.1.123 "echo CONNECTED_OK"

                        wsl ssh -o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null %SSH_USER%@192.168.1.123 "ansible-playbook -i /home/omar/ansiblefolder/inventory.ini /home/omar/ansiblefolder/apply-cluster.yml --vault-password-file /home/omar/ansiblefolder/vault_key.txt --ssh-extra-args='-tt' -vvv"

                        endlocal
                    '''
                }
            }
        }
    }
}
