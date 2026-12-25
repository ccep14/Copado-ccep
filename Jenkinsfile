pipeline {
    agent { label 'salesforce-cli' }

    options {
        skipDefaultCheckout()
        disableConcurrentBuilds()
        timestamps()
    }

    stages {

        stage('Checkout GitHub') {
            steps {
                checkout scm
                sh 'git rev-parse HEAD'
            }
        }

        stage('Prepare Salesforce Package') {
            steps {
                sh '''
                    set -e

                    sf --version

                    test -d objects
                    test -d profiles
                    test -d standardValueSets
                    test -f manifest/package.xml

                    mkdir -p mdapi

                    cp -R objects mdapi/
                    cp -R profiles mdapi/
                    cp -R standardValueSets mdapi/

                    cp manifest/package.xml mdapi/package.xml
                '''
            }
        }

        stage('Validate DEV') {
            steps {
                sh '''
                    sf project deploy start \
                      --metadata-dir mdapi \
                      --target-org DEV \
                      --dry-run \
                      --test-level RunLocalTests \
                      --wait 60
                '''
            }
        }

        stage('Deploy DEV') {
            steps {
                sh '''
                    sf project deploy start \
                      --metadata-dir mdapi \
                      --target-org DEV \
                      --test-level RunLocalTests \
                      --wait 60
                '''
            }
        }

        stage('QA Approval') {
            steps {
                input message: 'Approve deployment to QA?'
            }
        }

        stage('Validate QA') {
            steps {
                sh '''
                    sf project deploy start \
                      --metadata-dir mdapi \
                      --target-org QA \
                      --dry-run \
                      --test-level RunLocalTests \
                      --wait 60
                '''
            }
        }

        stage('Deploy QA') {
            steps {
                sh '''
                    sf project deploy start \
                      --metadata-dir mdapi \
                      --target-org QA \
                      --test-level RunLocalTests \
                      --wait 60
                '''
            }
        }

        stage('UAT Approval') {
            steps {
                input message: 'Approve deployment to UAT?'
            }
        }

        stage('Validate UAT') {
            steps {
                sh '''
                    sf project deploy start \
                      --metadata-dir mdapi \
                      --target-org UAT \
                      --dry-run \
                      --test-level RunLocalTests \
                      --wait 60
                '''
            }
        }

        stage('Deploy UAT') {
            steps {
                sh '''
                    sf project deploy start \
                      --metadata-dir mdapi \
                      --target-org UAT \
                      --test-level RunLocalTests \
                      --wait 60
                '''
            }
        }
    }

    post {
        success {
            echo 'Salesforce deployment completed successfully.'
        }

        failure {
            echo 'Salesforce deployment failed. Check Console Output.'
        }
    }
}
