pipeline {

    agent  {
        kubernetes {
            yamlFile 'agent-node.yaml'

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
                containner("node-tool"){
                    sh 'node -v'
                }               
                
            }
        }
    }

}