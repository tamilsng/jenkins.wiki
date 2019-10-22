https://www.youtube.com/watch?v=yXeDNEKuu7E&list=PLS1QulWo1RIbY8xXPqz6ad_sNHkIP3IXI&index=17
 
https://jenkins.io/doc/book/pipeline/
 
Install Pipeline Plugin
 
Create new item - Select pipeline
 
Select  GitHub project and enter the URL https://github.com/tamilsng/my-app.git
 
under pipeline - Select pipeline script
 
pipeline {
    agent any 
    stages {
        stage('clone repo and clean it') { 
            steps {
                sh "rm -rf my-app"
                sh "git clone https://github.com/tamilsng/my-app.git"
                sh "mvn clean -f my-app"
            }
        }
        stage('Test') { 
            steps {
                sh "mvn test -f my-app"
            }
        }
        stage('Deploy') { 
            steps {
                sh "mvn package -f my-app"
            }
        }
    }
}