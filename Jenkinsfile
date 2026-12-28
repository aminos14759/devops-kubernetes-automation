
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

        stage('Vault Integration') {
            steps {
                withCredentials([
                    string(credentialsId: 'vault-role-id', variable: 'VAULT_ROLE_ID'),
                    string(credentialsId: 'vault-secret-id', variable: 'VAULT_SECRET_ID')
                ]) {
                    sh '''
                        set +x

                        VAULT_ADDR="http://127.0.0.1:8200"

                        VAULT_TOKEN=$(curl -sS --fail \
                            --request POST \
                            --data "{\\"role_id\\":\\"${VAULT_ROLE_ID}\\",\\"secret_id\\":\\"${VAULT_SECRET_ID}\\"}" \
                            "$VAULT_ADDR/v1/auth/approle/login" |
                            python3 -c 'import json,sys; print(json.load(sys.stdin)["auth"]["client_token"])')

                        SECRET_JSON=$(curl -sS --fail \
                            --header "X-Vault-Token: $VAULT_TOKEN" \
                            "$VAULT_ADDR/v1/secret/data/devops-demo")

                        echo "$SECRET_JSON" | python3 -c '
import json,sys
data = json.load(sys.stdin)["data"]["data"]
assert "username" in data and "password" in data
print("SUCCESS: Jenkins authenticated with Vault AppRole.")
print("SUCCESS: Demo secret retrieved without displaying its values.")
'

                        unset VAULT_TOKEN SECRET_JSON
                    '''
                }
            }
        }
    }

    post {
        success {
            echo 'SUCCESS: Ansible deployment and Vault integration completed!'
        }
        failure {
            echo 'ERROR: Pipeline failed. Check the console output.'
        }
    }
}
