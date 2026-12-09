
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

        stage('SonarQube Analysis') {
            steps {
                withSonarQubeEnv('SonarQube') {
                    script {
                        def scannerHome = tool 'SonarScanner'
                        sh "${scannerHome}/bin/sonar-scanner"
                    }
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
