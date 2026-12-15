#!/usr/bin/env groovy

pipeline {
  agent any
    stages {
      stage('Init') {
        steps {
          checkout scm
          // Leftovers of an interrupted Publish Nexus: the Nexus .npmrc reads ${NPM_TOKEN}
          // and would break pnpm install
          sh 'rm -f .npmrc nexus-rename.js package.json.npmjs'
          sh './build.sh clean init'
        }
      }
      stage('Build') {
        steps {
          sh './build.sh build'
        }
      }
      stage('Publish') {
        steps {
          configFileProvider([configFile(fileId: '.npmrc-infra-front', variable: 'NPMRC')]) {
            sh 'cp $NPMRC .npmrc'
            sh './build.sh publish'
          }
        }
      }
      stage('Publish Nexus') {
        steps {
          // Transition: a Nexus failure marks the build unstable without undoing npmjs
          catchError(buildResult: 'UNSTABLE', stageResult: 'FAILURE') {
            // Read here, not in a global environment: a missing credential must not block npmjs
            withCredentials([usernamePassword(credentialsId: 'nexus-npm-publish', usernameVariable: 'NEXUS_NPM_USR', passwordVariable: 'NEXUS_NPM_PSW')]) {
              configFileProvider([
                configFile(fileId: '.npmrc-infra-front-nexus', variable: 'NPMRC'),
                configFile(fileId: 'nexus-rename.js', variable: 'NEXUS_RENAME')
              ]) {
                sh 'cp $NPMRC .npmrc && cp $NEXUS_RENAME nexus-rename.js'
                // Nexus uses basic auth: NPM_TOKEN carries base64(user:password) for _auth;
                // set +x keeps it out of the log (Jenkins only masks the raw password)
                sh 'set +x; export NPM_TOKEN=$(printf "%s:%s" "$NEXUS_NPM_USR" "$NEXUS_NPM_PSW" | base64 | tr -d "\\n") && ./build.sh publishNexusNpm'
              }
            }
          }
        }
        post {
          always {
            // The Nexus .npmrc reads ${NPM_TOKEN}: left in the workspace, it breaks the next
            // build's pnpm install
            sh 'rm -f .npmrc nexus-rename.js package.json.npmjs'
          }
        }
      }
    }
}

