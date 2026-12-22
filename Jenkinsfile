pipeline {
    agent any

    options {
        timestamps()
        disableConcurrentBuilds()
    }

    environment {
        IMAGE = "shopcalc-32:${env.BUILD_NUMBER}"
        CONTAINER = 'shopcalc-32'
    }

    stages {
        stage('Build') {
            steps {
                sh 'mvn -B -DskipTests clean compile'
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
                sh 'mvn -B -DskipTests package'
                archiveArtifacts artifacts: 'target/shopcalc.jar', fingerprint: true
            }
        }

        stage('Docker Image') {
            steps {
                sh 'docker build -t $IMAGE .'
            }
        }

        stage('Approval') {
            steps {
                timeout(time: 10, unit: 'MINUTES') {
                    input message: 'Deploy shopcalc-32 to port 8032?', ok: 'Deploy'
                }
            }
        }

        stage('Deploy') {
            steps {
                sh '''
                    if [ -z "$REG_NO" ]; then
                        echo "REG_NO is not set in Jenkins"
                        exit 1
                    fi
                    docker rm -f shopcalc-32 || true
                    docker run -d --name shopcalc-32 --restart unless-stopped -e REG_NO="$REG_NO" -p 8032:8080 $IMAGE
                '''
            }
        }

        stage('Smoke Test') {
            steps {
                sh '''
                    for i in 1 2 3 4 5 6 7 8 9 10; do
                        if curl -fs http://localhost:8032/health > /dev/null; then
                            break
                        fi
                        sleep 2
                    done
                    A=$(curl -fs "http://localhost:8032/score?x=2")
                    B=$(curl -fs "http://localhost:8032/score?x=5")
                    echo "score(2)=$A score(5)=$B"
                    [ "$A" = "20" ] && [ "$B" = "41" ]
                '''
            }
        }
    }

    post {
        success {
            echo 'SUCCESS: shopcalc-32 deployed on port 8032 and smoke test passed'
        }
        failure {
            echo 'FAILURE: pipeline failed, check the failed stage above'
        }
        always {
            sh 'docker image prune -f || true'
        }
    }
}
