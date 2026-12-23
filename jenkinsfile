pipeline {
    agent any
    triggers { pollSCM('H/2 * * * *') }
    options { timestamps(); disableConcurrentBuilds() }
    environment {
        JAVA_HOME = '/usr/lib/jvm/java-21-amazon-corretto'
        APP = 'shopcalc-165'
        PORT = '8165'
    }
    stages {
        stage('Build') {
            steps { sh 'mvn -B clean compile' }
        }
        stage('Test') {
            steps { sh 'mvn -B test' }
            post { always { junit 'target/surefire-reports/*.xml' } }
        }
        stage('Package') {
            steps {
                sh 'mvn -B package -DskipTests'
                archiveArtifacts artifacts: 'target/shopcalc.jar'
            }
        }
        stage('Docker Build') {
            steps { sh 'docker build -t $APP:$BUILD_NUMBER .' }
        }
        stage('Approval') {
            steps {
                timeout(time: 15, unit: 'MINUTES') {
                    input message: 'Deploy this build?', ok: 'Deploy'
                }
            }
        }
        stage('Deploy') {
            steps {
                sh '''
                    docker rm -f $APP || true
                    docker run -d --name $APP --restart unless-stopped \
                      -e REG_NO=FA23-BSE-165 -p $PORT:8080 $APP:$BUILD_NUMBER
                '''
            }
        }
        stage('Smoke Test') {
            steps {
                sh '''
                    for i in $(seq 1 30); do curl -sf localhost:$PORT/health && break; sleep 2; done
                    test "$(curl -sf "localhost:$PORT/score?x=5")" = "34"
                    test "$(curl -sf "localhost:$PORT/score?x=10")" = "59"
                '''
            }
        }
    }
    post {
        success { echo "SUCCESS: build ${BUILD_NUMBER} deployed" }
        failure { echo "FAILED: build ${BUILD_NUMBER}, check the console log" }
        always  { sh 'docker image prune -af' }
    }
}
