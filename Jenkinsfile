
pipeline {
    agent { label 'worker-node-1' }

    stages {
        
        stage('Install dependencies') {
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
                sh '.venv/bin/python -m pylint src/hello_web'
            }
        }

        // stage('SonarQube Analysis') {
        //     steps {
        //         withSonarQubeEnv('SonarQube') {
        //             script {
        //                 def scannerHome = tool 'SonarScanner'
        //                 sh "${scannerHome}/bin/sonar-scanner"
        //             }
        //         }
        //     }
        // }

        stage('SonarQube Analysis') {
            steps {
                withCredentials([
                    string(credentialsId: 'openbao-role-id', variable: 'BAO_ROLE_ID'),
                    string(credentialsId: 'openbao-secret-id', variable: 'BAO_SECRET_ID')
                ]) {
                    sh '''
                        set +x

                        BAO_ADDR="https://openbao-0.openbao-headless.openbao-ns.svc.cluster.local:8200"

                        LOGIN_RESPONSE=$(curl -sS --cacert /etc/openbao/ca.crt \
                            --request POST \
                            --data "{\"role_id\":\"$BAO_ROLE_ID\",\"secret_id\":\"$BAO_SECRET_ID\"}" \
                            "$BAO_ADDR/v1/auth/approle/login")

                        BAO_TOKEN=$(echo "$LOGIN_RESPONSE" | jq -r '.auth.client_token')

                        SECRET_RESPONSE=$(curl -sS --cacert /etc/openbao/ca.crt \
                            -H "X-Vault-Token: $BAO_TOKEN" \
                            "$BAO_ADDR/v1/kv/data/sonarqube")

                        SONAR_URL=$(echo "$SECRET_RESPONSE" | jq -r '.data.data.url')
                        SONAR_TOKEN=$(echo "$SECRET_RESPONSE" | jq -r '.data.data.token')

                        test -n "$SONAR_URL"
                        test -n "$SONAR_TOKEN"

                        export SONAR_HOST_URL="$SONAR_URL"
                        export SONAR_TOKEN="$SONAR_TOKEN"

                        echo "SonarQube credentials retrieved from OpenBao."
                        sonar-scanner \
                            -Dsonar.host.url="$SONAR_HOST_URL" \
                            -Dsonar.token="$SONAR_TOKEN"
                    '''
                }
            }
        }

        // stage('Build and save artifact') {
        //     steps {
        //         sh '''
        //             rm -rf dist
        //             .venv/bin/python -m build
        //         '''
        //         archiveArtifacts artifacts: 'dist/*', fingerprint: true
        //     }
        // }

        // stage('Build Docker Image') {
        //     steps {
        //         sh '''
        //             docker build \
        //                 -t python-hello:${BUILD_NUMBER} \
        //                 -t python-hello:latest .

        //             docker images | grep python-hello
        //         '''
        //     }
        // }

        // stage('Push to Docker Hub') {
        //     steps {
        //         echo 'DEBUG 1: Push stage started'

        //         withCredentials([
        //             usernamePassword(
        //                 credentialsId: 'docker-push-cred',
        //                 usernameVariable: 'DOCKERHUB_USER',
        //                 passwordVariable: 'DOCKERHUB_TOKEN'
        //             )
        //         ]) {
        //             sh '''
        //                 set -eu

        //                 echo "DEBUG 2: Credentials loaded"
        //                 DOCKERHUB_REPO="${DOCKERHUB_USER}/python-hello"

        //                 echo "DEBUG 3: Checking Docker access"
        //                 docker info >/dev/null

        //                 echo "DEBUG 4: Logging in"
        //                 # docker login --username <username> --password-stdin
        //                 echo "$DOCKERHUB_TOKEN" | docker login --username "$DOCKERHUB_USER" --password-stdin

        //                 echo "DEBUG 5: Tagging images"
        //                 # docker tag SOURCE_IMAGE[:TAG] TARGET_IMAGE[:TAG]
        //                 docker tag python-hello:${BUILD_NUMBER} "$DOCKERHUB_REPO:${BUILD_NUMBER}"
        //                 docker tag python-hello:latest "$DOCKERHUB_REPO:latest"

        //                 echo "DEBUG 6: Pushing images"
        //                 docker push "$DOCKERHUB_REPO:${BUILD_NUMBER}"
        //                 docker push "$DOCKERHUB_REPO:latest"

        //                 docker logout
        //                 echo "DEBUG 7: Push completed"
        //             '''
        //         }
        //     }
        // }

        // stage('Update GitOps Repository') {
        //     steps {
        //         dir('gitops') {
        //             git branch: 'main',
        //                 credentialsId: 'gitops-write-cred',
        //                 url: 'https://github.com/VenkatMaddala535/python-hello-gitops.git'

        //             sh '''
        //                 set -eu

        //                 git config user.name "VenkatMaddala535"
        //                 git config user.email "venkatmaddala777@gmail.com"

        //                 sed -i "s|image: venkatmaddala/python-hello:.*|image: venkatmaddala/python-hello:${BUILD_NUMBER}|" deployment.yaml

        //                 git add deployment.yaml

        //                 if git diff --cached --quiet; then
        //                     echo "No GitOps changes to commit"
        //                 else
        //                     git commit -m "Deploy python-hello build ${BUILD_NUMBER}"
        //                     git push origin HEAD:main
        //                 fi
        //             '''
        //         }
        //     }
        // }

    }
}
