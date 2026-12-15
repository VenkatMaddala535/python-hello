
pipeline {
    agent {
        label 'worker-node-1'
    }

    environment {
        VAULT_ADDR = 'http://vault-active.vault.svc.cluster.local:8200'
    }

    stages {

        stage('Install Dependencies') {
            steps {
                sh '''
                    python3.11 -m venv .venv
                    .venv/bin/python -m pip install -r requirements-dev.txt
                '''
            }
        }

        stage('Test') {
            steps {
                sh '''
                    mkdir -p reports
                    .venv/bin/python -m pytest --junitxml=reports/junit.xml
                '''
            }
            post {
                always {
                    junit 'reports/junit.xml'
                }
            }
        }

        stage('Pylint') {
            steps {
                sh '''
                    .venv/bin/python -m pylint src/hello_web
                '''
            }
        }

        stage('SonarQube Analysis') {
            steps {
                withCredentials([
                    string(credentialsId: 'vault-role-id', variable: 'ROLE_ID'),
                    string(credentialsId: 'vault-secret', variable: 'SECRET_ID')
                ]) {
                    script {

                        // Authenticate with HashiCorp Vault
                        writeJSON file: 'approle-login.json', json: [
                            role_id: env.ROLE_ID,
                            secret_id: env.SECRET_ID
                        ]

                        def loginResponse = sh(
                            script: '''
                                set +x
                                curl --fail --silent --show-error \
                                    --request POST \
                                    --header "Content-Type: application/json" \
                                    --data @approle-login.json \
                                    "$VAULT_ADDR/v1/auth/approle/login"
                            ''',
                            returnStdout: true
                        ).trim()

                        sh 'rm -f approle-login.json'

                        def login = readJSON text: loginResponse

                        if (!login.auth?.client_token) {
                            error('Vault AppRole authentication failed')
                        }

                        echo 'Vault authentication successful'

                        withEnv([
                            "VAULT_TOKEN=${login.auth.client_token}"
                        ]) {

                            // Retrieve SonarQube credentials
                            def secretResponse = sh(
                                script: '''
                                    set +x
                                    curl --fail --silent --show-error \
                                        --header "X-Vault-Token: $VAULT_TOKEN" \
                                        "$VAULT_ADDR/v1/kv/data/sonarqube"
                                ''',
                                returnStdout: true
                            ).trim()

                            def secretResult = readJSON text: secretResponse
                            def sonarData = secretResult.data.data

                            if (!sonarData.url || !sonarData.token) {
                                error('SonarQube URL or token missing in Vault')
                            }

                            echo 'SonarQube credentials retrieved successfully'

                            // Jenkins SonarScanner installation
                            def scannerHome = tool 'SonarScanner'

                            withEnv([
                                "SONAR_HOST_URL=${sonarData.url}",
                                "SONAR_TOKEN=${sonarData.token}",
                                "PATH+SONAR=${scannerHome}/bin"
                            ]) {

                                sh '''
                                    set +x

                                    echo "Checking SonarScanner..."
                                    sonar-scanner --version

                                    echo "Running SonarQube analysis..."

                                    sonar-scanner \
                                        -Dsonar.host.url="$SONAR_HOST_URL" \
                                        -Dsonar.token="$SONAR_TOKEN" \
                                        -Dsonar.python.coverage.reportPaths=coverage.xml

                                    echo "SonarQube analysis completed"
                                '''
                            }
                        }
                    }
                }
            }
        }
    }

    post {
        always {
            sh 'rm -f approle-login.json'
            echo 'Pipeline execution completed'
        }
    }
}
