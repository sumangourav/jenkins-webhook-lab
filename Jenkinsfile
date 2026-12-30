pipeline {
    agent {
        labels 'linux-agent'
    }
    parameters {
        choice(
            name: 'ENV',
            choices: ['dev', 'qa', 'prod'],
            description: 'select deployment env'
        )
        string (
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
                echo "Env: ${param.ENV}"
                echo "App Version: ${param.APP_VERSION}"
                echo "Run Tests: ${param.RUN_TESTS}"
            }
        }
        stage('App Build') {
            steps {
                echo "Building app version ${param.APP_VERSION}"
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
            echo "tests are completed successfully"
        }
    }
        stage('Deployment') {
            steps {
                echo "Deployeing the application to ${params.APP_VERSION}"
            }
        }
        
}
