
pipeline {
    agent {
        label 'worker-node-1'
    }

    environment {
        VAULT_ADDR = 'http://10.103.20.141:8200'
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

        // stage('SonarQube Analysis') {
        //     steps {
        //         script {

        //             // Vault connectivity check
        //             sh '''
        //                 echo "Checking Vault connectivity..."

        //                 curl --fail --silent --show-error \
        //                     --connect-timeout 5 \
        //                     "$VAULT_ADDR/v1/sys/health" \
        //                     -o /dev/null

        //                 echo "Vault connectivity successful"
        //             '''

        //             // Authenticate using Jenkins AppRole credentials
        //             withCredentials([
        //                 string(
        //                     credentialsId: 'vault-role-id',
        //                     variable: 'ROLE_ID'
        //                 ),
        //                 string(
        //                     credentialsId: 'vault-secret',
        //                     variable: 'SECRET_ID'
        //                 )
        //             ]) {

        //                 def loginResponse = sh(
        //                     script: '''
        //                         set +x

        //                         printf '{"role_id":"%s","secret_id":"%s"}' "$ROLE_ID" "$SECRET_ID" |
        //                         curl --silent --show-error \
        //                             --request POST \
        //                             --header "Content-Type: application/json" \
        //                             --data @- \
        //                             "$VAULT_ADDR/v1/auth/approle/login"
        //                     ''',
        //                     returnStdout: true
        //                 ).trim()

        //                 def login = readJSON text: loginResponse

        //                 if (!login.auth?.client_token) {
        //                     echo "Vault error: ${login.errors ?: 'Unknown authentication error'}"
        //                     error('Vault AppRole authentication failed')
        //                 }

        //                 echo 'Vault AppRole authentication successful'

        //                 // Retrieve SonarQube credentials
        //                 withEnv([
        //                     "VAULT_TOKEN=${login.auth.client_token}"
        //                 ]) {

        //                     def secretResponse = sh(
        //                         script: '''
        //                             set +x

        //                             printf 'X-Vault-Token: %s\\n' "$VAULT_TOKEN" |
        //                             curl --fail --silent --show-error \
        //                                 --header @- \
        //                                 "$VAULT_ADDR/v1/kv/data/sonarqube"
        //                         ''',
        //                         returnStdout: true
        //                     ).trim()

        //                     def secretResult = readJSON text: secretResponse
        //                     def sonarData = secretResult.data.data

        //                     if (!sonarData.url || !sonarData.token) {
        //                         error('SonarQube URL or token missing in Vault')
        //                     }

        //                     echo 'SonarQube credentials retrieved successfully'

        //                     // Configure SonarScanner
        //                     def scannerHome = tool 'SonarScanner'

        //                     withEnv([
        //                         "SONAR_HOST_URL=${sonarData.url}",
        //                         "SONAR_TOKEN=${sonarData.token}",
        //                         "PATH+SONAR=${scannerHome}/bin"
        //                     ]) {

        //                         sh '''
        //                             set +x

        //                             echo "Checking SonarScanner..."
        //                             sonar-scanner --version

        //                             echo "Starting SonarQube analysis..."

        //                             sonar-scanner \
        //                                 -Dsonar.python.coverage.reportPaths=coverage.xml

        //                             echo "SonarQube analysis completed"
        //                         '''
        //                     }
        //                 }
        //             }
        //         }
        //     }
        // }

        stage('SonarQube Analysis') {
            steps {
                withCredentials([
                    string(credentialsId: 'vault-role-id', variable: 'ROLE_ID'),
                    string(credentialsId: 'vault-secret', variable: 'SECRET_ID')
                ]) {
                    script {
                        def sonar = sh(
                            script: '''
                                set +x

                                TOKEN=$(curl -s --fail \
                                -X POST \
                                -d "{\\"role_id\\":\\"$ROLE_ID\\",\\"secret_id\\":\\"$SECRET_ID\\"}" \
                                "$VAULT_ADDR/v1/auth/approle/login" |
                                python3.11 -c "import sys,json; print(json.load(sys.stdin)['auth']['client_token'])")

                                curl -s --fail \
                                -H "X-Vault-Token: $TOKEN" \
                                "$VAULT_ADDR/v1/kv/data/sonarqube"
                            ''',
                            returnStdout: true
                        ).trim()

                        def data = readJSON text: sonar

                        withEnv([
                            "SONAR_HOST_URL=${data.data.data.url}",
                            "SONAR_TOKEN=${data.data.data.token}"
                        ]) {
                            def scanner = tool 'SonarScanner'
                            withEnv(["PATH+SONAR=${scanner}/bin"]) {
                                sh 'sonar-scanner'
                            }
                        }
                    }
                }
            }
        }

    }

    post {
        always {
            echo 'Pipeline execution completed'
        }
    }
}
