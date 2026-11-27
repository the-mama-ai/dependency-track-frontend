#!groovy

// Image-only build: https://github.com/the-mama-ai/jenkins-build-shared/blob/main/vars/mamaBuildDockerImage.groovy
// The SPA is built inside the image (docker/Dockerfile.jenkins), the agent needs only podman.
mamaBuildDockerImage(
    dockerfile: 'docker/Dockerfile.jenkins',
    // the root .dockerignore only lets in a pre-built dist/, the builder stage needs the sources
    dockerArgs: ['--ignorefile', 'docker/Dockerfile.jenkins.dockerignore'],
    // double-quoted by the library, so the shell expands these on the agent
    dockerBuildArgs: [
        'APP_VERSION=$(jq -r .version package.json)',
        'COMMIT_SHA=$GIT_COMMIT',
    ],
    versionProvider: { sh(returnStdout: true, script: 'jq -r .version package.json').trim() },
    // main/master/develop and tags publish by default; mama-extra carries our changes
    publishBranches: ['mama-extra'],
)
