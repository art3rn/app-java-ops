pipeline {
    agent any

    tools {
        jdk 'Java'
    }

    stages {
        stage('Checkout') {
            steps {
                git url: 'https://github.com/art3rn/app-java.git',
                    branch: 'main'
            }
        }

        stage('Compile') {
            steps {
                sh 'mkdir -p build/classes'
                sh '"$JAVA_HOME/bin/javac" -d build/classes Main.java'
            }
        }

        stage('Prepare Manifest') {
            steps {
                writeFile file: 'build/MANIFEST.MF',
                          text: 'Main-Class: Main\n\n'
            }
        }

        stage('Package') {
            steps {
                sh 'mkdir -p build/jar'
                sh '"$JAVA_HOME/bin/jar" cfm build/jar/MyApplication.jar build/MANIFEST.MF -C build/classes .'
            }
        }

        stage('Run') {
            steps {
                sh '"$JAVA_HOME/bin/java" -jar build/jar/MyApplication.jar'
            }
        }
    }
}
