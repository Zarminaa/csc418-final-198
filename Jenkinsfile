
pipeline {
    agent any

    options {
        timestamps()
        disableConcurrentBuilds()
    }

    triggers {
        pollSCM('H/2 * * * *')
    }

    environment {
        IMAGE_NAME = 'shopcalc-198'
        CONTAINER_NAME = 'shopcalc-198'
        APP_PORT = '8198'
        REG_NO = '198'
    }

    stages {

        stage('Build') {
            steps {
                checkout scm
                sh 'mvn -B -DskipTests compile'
            }
        }

        stage('Test') {
            steps {
                sh 'mvn -B test'
            }
            post {
                always {
                    junit 'target/surefire-reports/*.xml'
                }
            }
        }

        stage('Package') {
            steps {
                sh 'mvn -B package -DskipTests'

                archiveArtifacts(
                    artifacts: 'target/shopcalc.jar',
                    fingerprint: true
                )
            }
        }

        stage('Docker Build') {
            steps {
                sh '''
                    docker build \
                    -t ${IMAGE_NAME}:${BUILD_NUMBER} .
                '''
            }
        }

        stage('Manual Approval') {
            steps {
                timeout(time: 5, unit: 'MINUTES') {
                    input message: 'Approve ShopCalc deployment?',
                          ok: 'Deploy'
                }
            }
        }

        stage('Deploy') {
            steps {
                sh '''
                    docker rm -f ${CONTAINER_NAME} || true

                    docker run -d \
                      --name ${CONTAINER_NAME} \
                      --restart unless-stopped \
                      -p ${APP_PORT}:8080 \
                      -e REG_NO=${REG_NO} \
                      ${IMAGE_NAME}:${BUILD_NUMBER}
                '''
            }
        }

        stage('Smoke Test') {
            steps {
                sh '''
                    sleep 5

                    RESULT1=$(curl -fsS \
                      --retry 10 \
                      --retry-connrefused \
                      --retry-delay 2 \
                      "http://localhost:${APP_PORT}/score?x=10")

                    RESULT2=$(curl -fsS \
                      "http://localhost:${APP_PORT}/score?x=5")

                    echo "First result: $RESULT1"
                    echo "Second result: $RESULT2"

                    test "$RESULT1" = "23"
                    test "$RESULT2" = "13"

                    echo "Smoke tests passed!"
                '''
            }
        }
    }

    post {
        success {
            echo 'SUCCESS: ShopCalc deployed and smoke tests passed!'
        }

        failure {
            echo 'FAILURE: ShopCalc pipeline failed. Check Console Output.'
        }

        always {
            sh 'docker image prune -f'
        }
    }
}
