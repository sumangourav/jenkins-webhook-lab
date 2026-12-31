pipeline {

    agent {
        label 'linux-agent'
    }

    parameters {

        choice(
            name: 'ENV',
            choices: ['dev', 'qa', 'prod'],
            description: 'Select deployment environment'
        )

        string(
            name: 'APP_VERSION',
            defaultValue: '1.0.0',
            description: 'App Version'
        )

        booleanParam(
            name: 'RUN_TESTS',
            defaultValue: true,
            description: 'Execute app tests'
        )
    }

    stages {

        stage('Build Stage') {
            steps {
                echo "Env: ${params.ENV}"
                echo "App Version: ${params.APP_VERSION}"
                echo "Run Tests: ${params.RUN_TESTS}"
            }
        }

        stage('App Build') {
            steps {
                echo "Building app version ${params.APP_VERSION}"
            }
        }

        stage('Testing App') {
            when {
                expression {
                    return params.RUN_TESTS
                }
            }
            steps {
                echo "Running app tasks"
                echo "Tests completed successfully"
            }
        }

        stage('Deployment') {
            steps {
                echo "Deploying application to ${params.ENV}"
            }
        }
    }

    post {
        success {
            echo 'Pipeline completed successfully'
        }

        failure {
            echo 'Pipeline failed'
        }

        always {
            echo 'Pipeline execution finished'
        }
    }
}
