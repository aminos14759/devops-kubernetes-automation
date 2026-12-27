
pipeline {
    agent any

    options {
        timestamps()
    }

    environment {
        ANSIBLE_DIR = 'ansible'
    }

    stages {
        stage('Checkout') {
            steps {
                echo 'Repository already checked out by Jenkins SCM'
            }
        }

        stage('Validate Ansible') {
            steps {
                dir("${ANSIBLE_DIR}") {
                    sh 'ansible-inventory -i inventory/hosts.ini --list'
                    sh 'ansible-playbook -i inventory/hosts.ini --syntax-check playbooks/site.yml'
                }
            }
        }

        stage('Test Connectivity') {
            steps {
                dir("${ANSIBLE_DIR}") {
                    sh 'ansible k8s_cluster -i inventory/hosts.ini -m ping'
                }
            }
        }

        stage('Deploy') {
            steps {
                dir("${ANSIBLE_DIR}") {
                    sh 'ansible-playbook -i inventory/hosts.ini playbooks/site.yml'
                }
            }
        }
    }

    post {
        success {
            echo 'SUCCESS: Ansible deployment completed!'
        }
        failure {
            echo 'ERROR: Pipeline failed. Check the console output.'
        }
    }
}
