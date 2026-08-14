node {

    stage('Build') {
        echo 'Starting Build Stage...'

        writeFile file: 'build.txt',
                  text: 'Application build completed successfully.'

        echo 'Build completed successfully.'
    }

    stage('Test') {
        echo 'Starting Test Stage...'

        if (fileExists('build.txt')) {
            echo 'Test passed: Build file exists.'
        } else {
            error 'Test failed: Build file does not exist.'
        }

        echo 'All tests passed successfully.'
    }

    stage('Deploy') {
        echo 'Starting Deploy Stage...'

        writeFile file: 'deploy.txt',
                  text: 'Application deployed successfully.'

        echo 'Deployment completed successfully.'
    }
}
