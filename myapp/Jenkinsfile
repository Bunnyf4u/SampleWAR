pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                git 'https://github.com/Bunnyf4u/SampleWAR.git'
            }
        }

        stage('Build') {
            steps {
                sh 'mvn -f myapp/pom.xml clean package'
            }
        }

        stage('Upload to S3') {
            steps {
                sh 'aws s3 cp myapp/target/myapp.war s3://my-ci-cd-project-1/'
            }
        }

        stage('Deploy to Tomcat') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'tomcat-creds',
                    usernameVariable: 'USER',
                    passwordVariable: 'PASS'
                )]) {

                    sh '''
                    curl -v -u $USER:$PASS \
                    -T myapp/target/myapp.war \
                    "http://54.144.107.37:8080/manager/text/deploy?path=/myapp&update=true"
                    '''
                }
            }
        }
    }
}
