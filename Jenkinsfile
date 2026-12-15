pipeline {

    agent  {
        kubernetes {
            yaml '''
            apiVersion: v1
            kind: Pod
            spec:
                containers:
                - name: herramientas
                  image: alpine:3.23
                  command:
                    - cat
                  tty: true
                - name: node-tool
                  image: node:24 
                  command:
                    - cat
                  tty: true
            '''

        }
    }

    stages  {
        stage("Primer paso"){
            steps{
                sh 'echo "saludos desde el terminal en mi primer stage de jenkis"'
                sh 'echo "saludos otra vez desde el terminal en mi primer stage de jenkis"'

            }
        }
        stage("Segundo paso"){
            steps{
                sh 'echo "saludos desde el terminal en mi segundo stage de jenkis."'
                sh 'echo "saludos otra vez desde el terminal en mi segundo stage de jenkis."'
            }
        }
        stage("Tercer paso"){
            steps{
                containner('node-tool'){
                    sh 'node -v'
                }               
                
            }
        }
    }

}