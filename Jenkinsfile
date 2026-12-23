// This is a pipeline script in Jenkinsfile format
// as part of this pipeline we will build java code 
// we will compile the code, review the code and test & package the code
// we will also generate pmd report and test report and publish the reports in jenkins
// post build after the 'Test the Code'
pipeline {
    agent any // any represents current ec2 server where pipeline is running
 
    tools {
        maven 'mymaven' // maven is the name of the tool configured in jenkins

    }

    stages {
        stage('Checkout Code') {
            steps {
                // Checkout the code from version control
                git 'https://github.com/sandesh-hub-c/DevOpsCodeDemo.git'  
            }
        }
        stage('Code Review') {
            steps {
                // Run PMD code analysis
                sh 'mvn pmd:pmd'
                // Publish PMD report
            }
            post {
                always {
                    echo 'Code review completed'
                }
                success {
                    echo 'Code review successful'
                    echo 'Generating PMD trend report in Jenkins'
                    recordIssues sourceCodeRetention: 'LAST_BUILD', tools: [pmdParser(pattern: '**/pmd.xml')]
                }
                failure {
                    echo 'Code review failed'
                    echo 'Please check the PMD report in target/pmd.xml for details'
                }
            } 
        }   
    
        stage('Compile the code') {
            steps {
                // Compile the code using Maven
                sh 'mvn compile'
            }
        }
        stage('Test the code') {
            steps {
                // Run unit tests using Maven
                sh 'mvn test'
            }
            post {
                success {
                    echo 'Testing successful'
                    echo 'Generating test report in Jenkins'
                    echo 'Publishing test report in Jenkins'
                    junit '**/target/surefire-reports/*.xml'
                }
                failure {
                    echo 'Testing failed'
                }
            }
        }
        stage('Package the code') {
            steps {
                // Package the code into a JAR file using Maven
                sh 'mvn package'
            }
        }
    }
}
