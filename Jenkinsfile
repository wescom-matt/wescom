// Jenkinsfile for wescom-matt/wescom
// The repo has no project file or SDK, so this only lists the workspace and passes.
// No image build and no deploy.

def podYaml = '''
apiVersion: v1
kind: Pod
spec:
  serviceAccountName: jenkins-agent
  securityContext:
    runAsUser: 1000
    runAsGroup: 1000
    fsGroup: 1000
  containers:
    - name: jnlp
      image: jenkins/inbound-agent:3396.ve02b_5cde31b_2-5-jdk21
      resources:
        requests: {cpu: 100m, memory: 256Mi}
        limits: {memory: 512Mi}
      volumeMounts:
        - {name: mirror, mountPath: /git-mirror, readOnly: true}
    - name: shell
      image: python:3.12-slim
      command: [cat]
      tty: true
      env:
        - {name: HOME, value: /tmp}
      resources:
        requests: {cpu: 100m, memory: 128Mi}
        limits: {memory: 256Mi}
      volumeMounts:
        - {name: cache, mountPath: /cache}
  volumes:
    - name: cache
      persistentVolumeClaim:
        claimName: ci-cache
    - name: mirror
      hostPath:
        path: /home/mwescom/git-mirror
        type: Directory
'''

pipeline {
  agent { kubernetes { yaml podYaml } }
  options {
    timeout(time: 15, unit: 'MINUTES')
    disableConcurrentBuilds()
    buildDiscarder(logRotator(numToKeepStr: '15'))
    timestamps()
  }
  stages {
    stage('List files') {
      steps {
        container('shell') {
          sh '''
            set -eu
            ls -la
          '''
        }
      }
    }
  }
}
